# Cancellations, refunds and corrections

How an invoice is corrected once it exists.

An issued invoice's figures are never edited and no invoice is ever deleted. **The caller says what
happened; Numbers decides what document that makes**, under the rules the invoice's issuer works
with at that moment. So the same request produces today's document now and a Verifactu one once that
module is enabled for the issuer, and no caller changes.

## What can be asked for

Three kinds, through the API ([[api-contract#Corrections]]) or by a person in the interface:

| Kind | What happened |
|---|---|
| **Refund** | Money went back, all of it or part |
| **Cancellation** | The invoice should never have existed |
| **Customer data** | The customer's name, tax id, address, email or phone on it was wrong |

## Today, with no compliance module

What Litmind does now, kept, with its defects left behind (see
[[litmind-integration#Deliberate differences from today]]).

**A refund or a cancellation is a negative invoice** in the corrective series of the original's
series (`WEB` corrects into `WEBANULACION`), carrying a structured pointer to the invoice it
corrects.

- It is an invoice of **the original's issuer**, printed with that issuer's identity on the day of
  the correction, whatever series the caller's site names now. See [[issuers-and-series#The rules]].
- It uses **the original's own rates, currency and exchange rate**, read from the original.
- **Several partial refunds are allowed**, each its own document, until nothing is left. Numbers
  checks each amount against what remains and refuses more: the caller holds no invoice and is not
  trusted for that.
- A cancellation is the same document for the whole amount, with its reason recorded.

**A correction of customer data amends the invoice in place.** The old and new values, the author
and the time are recorded, the invoice and its corrections change together, and a new PDF is stored
beside the old one, which is kept. Litmind does exactly this today, from the admin's customer data
screen.

This is today's practice and is carried over because Litmind's invoices are to stay as they are. It
is also the first thing a compliance module replaces, and whether it should wait for one is a
question for Victor: the invoicing regulation asks for a corrective invoice when an issued invoice's
data was wrong.

## Preventing it at the bottom

The best correction is the one never needed. Duplicate invoices are prevented structurally, not by a
validation rule at the API.

### Two different duplicates, and only one of them is caught for us

| | **Same code** | **Same sale** |
|---|---|---|
| What it is | Two invoices sharing a series and number | Two invoices, each with its own valid number, for one payment |
| In our data | **8 invoices**, from the numbering race. See [[source-data-findings#Duplicate codes]] | **88 invoices**, the January 2026 PayPal incident |
| Who notices | Anyone who compares codes; under Verifactu the AEAT rejects the second outright | **Only we can.** Each has a distinct identity, so nothing looks wrong |

The second is the worse problem. A same-code duplicate is loud. A same-sale duplicate is silent, and
becomes a customer charged once and invoiced twice, correctable only by issuing further documents.

### Three structural defences

1. **Numbering is serialised**: the issuance transaction locks the issuer's row and then the series
   row, so two concurrent issuances cannot take the same number. See
   [[architecture#One writer per issuer]].
2. **Unique constraints** on `(series, number)` and on `(issuer, code)`, so the database refuses a
   duplicate even if the application is wrong.
3. **Idempotency on the payment's identity**, so a retried request returns the original invoice
   instead of issuing a second one. See [[api-contract#Idempotency]].

**The first two close the same-code case. Only the third closes the same-sale case**, which is why
the caller's key identifies the *payment* and not the request: the Stripe invoice id, the PayPal
transaction id, the refund id, each stable across every retry.

## Who triggers the Stripe refund

**Litmind, not Numbers v2.** The source application moves the money; Numbers records the fiscal
consequence. A refund is a commercial act; the correction is the fiscal document about it.

- **A refund in Litmind is never only a refund.** It cancels the noticeboard ad, revokes the
  membership, sends the email. Numbers has no business knowing any of that.
- **Blast radius.** Giving Numbers the Stripe keys of every application, with refund permission,
  would mean a Numbers compromise can move money.
- **Atomicity is not available anyway.** Stripe is an external system; no transaction spans it and
  our database whichever side calls it. Put the sequence where the other consequences already live.

## Ordering, which is the part that matters

Refund **first**, record **second**. The two failure modes are not symmetrical:

- Refund succeeds, correction not yet issued: a temporary gap, fully recoverable, because the
  request is a durable row that will be delivered.
- Correction issued, refund fails: a permanent document asserting a refund that never happened,
  correctable only by yet another document.

So the correction is requested **keyed on what the processor says of that refund**, exactly as an
invoice is keyed on its payment. Where the notification names the refund, that is its id. Stripe's
names the payment and what it has given back of it in all, and not always one refund, so Litmind's
key is the payment with that figure (see [[litmind-integration#Refunds]]): one refund delivered twice
is one correction, and two refunds are two.

## The trigger is the processor's notification, not the button

Litmind already handles Stripe's `charge.refunded` and creates the refund invoice there. **It stays
there**: a refund made by hand in the Stripe dashboard is then recorded exactly like one made from
the admin. If the trigger moved to the button, dashboard refunds would silently produce no document.

Two details of that notification:

- Stripe reports the total refunded so far. Litmind sends **this refund's own amount**.
- The admin's "refund by hand", where the money goes back outside Stripe, requests the correction
  itself.

PayPal refunds, disputes and chargebacks produce no correction at all today. See
[[litmind-integration#Found in Litmind, for the owner to decide]].

## Foreign-currency corrections

A correction of a USD invoice is issued in USD, and uses **the exchange rate stored on the original
invoice**, never the rate of the day it is corrected. A refund converted at a different rate from
the sale does not net against it. See [[money#Corrections carry the original rate]].

## Reconciliation

A daily job in Litmind lists the processor's refunds and asserts that each has exactly one
correction, and each correction a refund. It is the only thing that catches a whole class of silent
divergence. See [[litmind-integration#Requesting an invoice]].

## The partial refund flow

1. An operator, or an automatic path, decides on a partial refund of an invoice, amount `A`.
2. Litmind refunds `A` through Stripe and applies its own consequences.
3. Stripe's notification arrives carrying the refund's id.
4. Litmind writes a correction request: the invoice, the amount, the reason, keyed as said above.
5. Numbers issues the correction for `A`, renders and stores its PDF, and returns it.

## Under Verifactu

For the later stage: what the forms above become for an issuer once the module is enabled. Kept here
because it was researched against the AEAT's own text and will be needed. See [[verifactu]].

### Five cases, from the AEAT's developer FAQ

Section 17 ("Forma de proceder ante errores cometidos al facturar", version 1.3, 4 December 2025):

| # | When | What to do |
|---|---|---|
| 1 | Error found **before** the invoice is issued | Just fix it. No record exists yet |
| 2a | Error found after issuance, of a kind the invoicing regulation covers (amounts, content, anything printed) | **A corrective invoice**, type R1 to R5 |
| 2b | Error in **internal record fields** that do not appear on the invoice, such as a classification code | **A remedial record** (*alta de subsanación*). "Should be very infrequent" |
| 2c | Error affects neither the invoice nor any record field | Fix it. No new record |
| 2d | The whole invoice **should never have existed** | **An annulment record** (art. 11). "Should be very infrequent" |

So under the module a correction of customer data stops being an amendment in place: it is a
corrective invoice.

### The test for annulment is whether the operation was real

> Con carácter general, todas las facturas emitidas, en la medida en que respondan a operaciones
> realmente efectuadas (como es el caso habitual) **no pueden anularse**.

Annulment applies "cuando se haya emitido erróneamente una factura", and the example given is an
invoice for a service that was never performed. The criterion is **the reality of the operation**,
not whether money moved and not whether the document was delivered. A refund of a real sale can
never be an annulment, however completely the money went back.

Delivery is a secondary consideration: if the faulty invoice was **not** delivered to the customer,
that supports annulling it and issuing a fresh correct original.

The extra invoices of January 2026 describe operations that never happened, which is the annulment
case; where one was delivered, it is worth asking Victor.

### Rejected is not accepted with errors

If the AEAT **rejects** a record, it does not exist there, and it is sent again as a remedial record
carrying `Subsanacion = "S"` and `RechazoPrevio = "X"`. If it was **accepted with errors**, it stays
there with them and is corrected by an ordinary remedial record. Two states, never collapsed into
one.

### `TipoFactura`: the legal grounds of the correction

R1 to R5 are not severities or amounts. They say **under which article of the VAT law** the
correction is made:

| Code | Meaning |
|---|---|
| `F1` | Ordinary invoice, with full recipient details |
| `F2` | Simplified invoice, no recipient identified. **Open whether consumer invoices should be these** |
| `F3` | An invoice replacing simplified invoices already declared. Not applicable |
| `R1` | Corrective under **art. 80.Uno, Dos and Seis** of the VAT law, and for an error grounded in law: the operation is wholly or partly cancelled, the price is altered afterwards, or the wrong rate was applied |
| `R2` | Corrective under **art. 80.Tres**: the customer is in insolvency proceedings |
| `R3` | Corrective under **art. 80.Cuatro**: bad debts, after the legal process |
| `R4` | Corrective, **everything else**: in practice, data that is not the tax base |
| `R5` | Corrective of simplified invoices |

The expected mapping, **to confirm with Victor**:

| Our case | Expected |
|---|---|
| A sale refunded, wholly or in part | **R1** |
| A duplicate invoice the customer received | **R1** |
| Wrong customer name, address or tax id | **R4** |
| Wrong VAT rate applied | **R1** |
| Bad debt, customer insolvency | R3, R2. Not built |

If consumer invoices turn out to be simplified, **R5** takes over for those.

### `TipoRectificativa`: how the correction is expressed

A second, independent axis.

- **`I`, by difference.** States only the change. A 20 EUR refund on a 100 EUR invoice carries -20.
- **`S`, by substitution.** Restates the corrected invoice in full, and declares the original
  amounts being replaced.

**Use `I` for every refund, partial and full alike**: one code path, and the difference is what
actually happened. `S` earns its place when an invoice is reissued in full, which is the data
correction.

Every corrective invoice names the invoices it corrects (`FacturasRectificadas`). The core stores
that pointer from the first release, and the migration brings it for the history. See [[migration]].

## Related

- [[api-contract]]
- [[issuers-and-series]]
- [[compliance-modules]]
- [[verifactu]]
- [[money]]
