# Money

How amounts are represented, stored and moved. Decided 2026-09-06.

## Never a float, never a double, anywhere

The existing systems get this wrong in both directions: old Numbers stores money as `float` (single
precision, about seven significant digits), Litmind as `double`. Neither can represent a decimal
amount exactly, and both accumulate error under arithmetic.

Numbers v2 stores money as an **integer of minor units plus an explicit scale**, wrapped in value
objects, and never converts to a floating point type at any point in its life. That includes the
API, see [[#Money on the wire]].

## The value objects

**`Currency`.** An ISO 4217 code and its natural scale (EUR 2, JPY 0). A small closed set,
immutable, comparable by identity.

**`Amount`.** A scaled integer with no currency: an integer of minor units plus a scale. This is the
decimal type, used for amounts, percentages and rates.

**`Money`.** An `Amount` and a `Currency` together. Every monetary field on an invoice is one of
these.

Rules the objects enforce:

- **Immutable.** Every operation returns a new instance.
- **Mixing currencies throws.** Adding EUR to USD is a programming error, not a conversion.
- **Addition and subtraction of the same currency are exact**, with no rounding, ever.
- **Multiplication by a rate does not round implicitly.** Applying a VAT percentage produces a
  higher-scale result, and turning it back into a payable amount requires an explicit, named
  rounding call with a stated mode. There is no operator that quietly loses precision.

## Scale

Currency scale is not enough on its own. Litmind's existing data carries amounts like `3.949`, and
`invoices::create()` rounds to **four** decimal places throughout. Line-level amounts genuinely need
more precision than the currency's two.

So scale is stored explicitly alongside the integer rather than derived from the currency:

| Field | Type | Example |
|---|---|---|
| `amount_minor` | `BIGINT` | `39490` |
| `scale` | `SMALLINT` | `4` |
| `currency` | `CHAR(3)` | `EUR` |

**An invoice's figures carry four decimals in the personal issuer's series, as Litmind's always
have**, and are shown with the currency's two. The number of decimals belongs to an issuer's rule
set, so the company's series can carry two from their first invoice. See
[[tax-determination#Rounding]].

## Currencies

**EUR and USD** for now. Both are already live: of Litmind's 58,807 invoices, 58,649 are EUR and
**111 are USD**, issued continuously between 2019-05-06 and 2025-12-29. USD is not hypothetical and
cannot be treated as a future feature.

`Currency` is a closed set, so adding a third later is a data change rather than a design change.

### Tax figures stay in the invoice's own currency

**Decided (owner, 2026-09-06).** A USD invoice carries its taxable base, tax and total in USD. There
is no second set of figures in EUR.

**And the exchange rate to EUR at the time of the invoice is stored on the invoice itself**, which
is what makes this decision safe: if the gestor or the AEAT turns out to require a euro figure
somewhere, it is derivable exactly, from a rate captured at the right moment rather than looked up
afterwards. The decision costs nothing and forecloses nothing.

### The exchange rate is part of the invoice

The rate used is **captured at issuance and stored permanently on the invoice**, together with its
date and its source. It is never recomputed.

This is not tidiness. A figure in euros drawn in 2030 from a rate fetched in 2030 would not match
what was reported in 2026, and once a compliance module hashes the amounts, a re-derived rate is a
broken record.

Store: the rate as an exact decimal at high scale, the rate date, and the source that published it.

**CONFIRM** which rate applies: the usual answer is the reference rate published by the Banco de
España or the ECB for the day of the sale, but Victor should say.

### Rate availability must never block issuance, and never be guessed

Fetching a rate from an external service at issuance time would put an outside dependency in the
middle of the one operation that must not fail unpredictably.

So: rates are **cached locally and refreshed on a schedule**, and issuance reads only from the local
store. If no rate is available for the date required, Numbers v2 **refuses to issue** rather than
using yesterday's, or the nearest, or a default. Consistent with
[[architecture#Rejecting is the safe default]]: an invoice with a guessed rate is wrong forever.

A missing rate raises an alert, not a fallback, and the caller is told it is temporary: the same
request succeeds once the rate is there. See [[api-contract#Answers]].

### Order of operations

1. Compute the invoice in **its own currency**, with its own rounding, exactly as a EUR invoice is
   computed.
2. Where a figure in euros is needed (the statistics, a compliance module's record), convert the
   invoice's **figures** at its stored rate.
3. Round the converted figures once, at that point.

Never convert the inputs and then compute, and never convert an already-rounded total by a second
route: the two paths disagree by cents and both would be defensible, which is how a discrepancy
becomes unresolvable.

### `ExchangeRate` is a value object too

From currency, to currency, an exact decimal rate at high scale, a date, and a source.

`Money::convertTo(Currency, ExchangeRate)` is explicit and takes the rate as an argument. It never
fetches one. A conversion with no rate passed is a compile-time impossibility, not a runtime
lookup.

### Corrections carry the original rate

A correction of a foreign-currency invoice uses **the rate stored on the invoice it corrects**, not
today's rate. Otherwise the correction does not net against the original and the books never
balance. See [[corrections]].

## Rounding

Rounding happens in exactly two places, and nowhere else:

1. When a tax figure is computed from a base and a rate.
2. When a figure is converted to another currency.

Both use **half up** (round half away from zero), the ordinary convention for VAT in Spain (owner,
2026-09-06). Both are explicit calls, never a side effect of storage or display.

The taxable base is never rounded: it is what is left of the amount charged once the tax figures are
taken out, which is what makes the invariant below hold on every invoice Numbers issues. See
[[tax-determination#Rounding]].

## The invariant that catches everything

A `TaxBreakdown` value object (English field names throughout, see [[naming]]) that guarantees, in
its constructor, that

```
taxableBase + vat - withholding == total
```

exactly, as integers, and refuses to exist otherwise. Rounding errors are invisible until they break
this, so make it impossible to construct a breakdown that does.

Imported invoices are the one exception, and a bounded one: Litmind rounded each figure on its own,
so an imported breakdown may be off by one unit of the fourth decimal. It is built through a
separate, named constructor that accepts exactly that and nothing larger, used only by the import.
See [[migration#Reconciliation is the deliverable]].

## Money on the wire

The API must **not carry money as a JSON number.** Most JSON parsers turn a bare number into a
double, which silently reintroduces exactly the problem the storage model exists to avoid.

Money crosses the API as a decimal **string** (`"3.9490"`) with its currency beside it. The same
rule holds for anything persisted as JSON and for anything sent to a chart.

## Migration conversion

Converting old Numbers' `float` and Litmind's `double` into integer minor units is a place to be
careful. A stored float of `3.949` may actually be `3.94899999...`, and a direct cast to integer
truncates it to `3948`.

**Convert through the decimal string representation** (`printf("%.4f")` or the database's own
`CAST(... AS DECIMAL(18,4))`), never by multiplying the float and casting.

Then reconcile: for every invoice, the `TaxBreakdown` invariant must hold within the tolerance
above, and the summed totals per series per fiscal year must match the source system exactly. See
[[migration#Reconciliation is the deliverable]] and
[[source-data-findings#Amount precision]].

## Related

- [[architecture]]
- [[api-contract]]
- [[migration]]
