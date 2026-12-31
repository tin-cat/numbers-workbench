# Money

How amounts are represented, stored and moved. Decided 2026-09-06.

## Never a float, never a double, anywhere

The existing systems get this wrong in both directions: old Numbers stores money as `float` (single
precision, about seven significant digits), Litmind as `double`. Neither can represent a decimal
amount exactly, and both accumulate error under arithmetic.

Numbers v2 holds money in **exact decimals** and never converts to a floating point type at any
point in its life. That includes the API, see [[#Money on the wire]].

- **In the database: `DECIMAL(18,4)`**, which is exact, with the currency in a column beside it
  (owner, 2026-12-30). Sums and comparisons in SQL are then exact and need no care about scales.
- **In the code: value objects built on an established decimal library** (brick/math). No decimal
  arithmetic is written by hand.

## The value objects

**`Currency`.** An ISO 4217 code and its natural scale (EUR 2, JPY 0). A small closed set,
immutable, comparable by identity.

**`Amount`.** An exact decimal with no currency, used for amounts, percentages and rates.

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

The database keeps four decimals for every figure. How many of them an invoice **uses** is a rule of
its issuer, not a column:

**An invoice's figures carry four decimals in the personal issuer's series, as Litmind's always
have**, and are shown with the currency's two. The number of decimals belongs to an issuer's rule
set, so the company's series can carry two from their first invoice. See
[[tax-determination#Rounding]].

## Currencies

**EUR, USD and GBP.** Invoices are issued in EUR and USD; expenses also arrive in GBP, as old
Numbers has today. EUR and USD invoices are both already live: of Litmind's 58,807 invoices, 58,649 are EUR and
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

Store: the rate as an exact decimal at high scale, **the date of the rate**, and the source that
published it.

**CONFIRM** which rate applies: the usual answer is the reference rate published by the Banco de
España or the ECB for the day of the sale, but Victor should say.

As built, until Victor says otherwise: the **ECB's euro foreign exchange reference rates** (the
Banco de España publishes the same figures). The bank says what one euro bought; Numbers keeps that
figure as published and, beside it, one divided by it to ten decimals, which is the rate written on
the invoice with the source "ECB, inverted". The source sits behind a port, so another publisher is
another adapter and nothing else.

### Which rate

**The most recent rate published on or before the day** (owner, 2026-12-30). No rate is published at
weekends or on holidays, so a sale on a Saturday uses Friday's.

**The date of the rate used is always recorded and always shown**, on every invoice, expense,
balance or figure a rate was applied to, whether or not it is the same day: wherever a converted
amount appears, the rate and its date appear with it.

Rates are **cached locally and refreshed on a schedule**; issuance reads only from the local store
and never waits on an outside service. A rate that has not been refreshed for several days raises an
alert, because it means the fetching has stopped, and the invoices keep being issued with the last
rate held and its date. Only when **no rate at all** is held for a currency does Numbers refuse, and
say it is temporary. See [[api-contract#Answers]].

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

exactly, and refuses to exist otherwise. Rounding errors are invisible until they break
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

Converting old Numbers' `float` and Litmind's `double` into exact decimals is a place to be
careful. A stored float of `3.949` may actually be `3.94899999...`, and a careless conversion
truncates it to `3.9489`.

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
