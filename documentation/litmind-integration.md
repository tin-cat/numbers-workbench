# Litmind's side

What changes in the Litmind engine (`litmind-web`) so that Numbers v2 issues its invoices. Studied
against `litmind-web` at commit `ef33bc6d4` on 2026-12-30; file and line references are to that
commit. The work is planned and done from this project (owner, 2026-12-30), under `litmind-web`'s
own rules for commits and deploys.

## Today, in one paragraph

One method writes every invoice: `invoices::create()` (`app/classes/invoices/invoices.class.php`).
It has seven callers, all running inside a web request or a webhook. It decides the tax from the
member's country, province and invoicing data, splits the charged amount, takes the next number with
an unlocked read, stores the row, then tells old Numbers and emails the member. The PDF is never
stored: it is rebuilt on every request. Twenty-two places read the local invoice tables.

## Requesting an invoice

| Today's caller | Event | After |
|---|---|---|
| `stripe.class.php:1627`, in `eventInvoicePaymentSucceeded()` | Membership start, renewal, plan change | Writes a request |
| `payment.class.php:231` | PayPal payment: renewal, one-off, admin "mark as paid" | Writes a request |
| `PaidPublicationService.php:72` | One paid noticeboard publication | Writes a request |
| `PublicationPacksService.php:576` | Publication pack | Writes a request |
| `CreditPacksService.php:110` | AI Studio credit pack | Writes a request |
| `invoice.class.php:808`, `refund()` | Refund | Writes a correction request |
| `service_tools.class.php:11837` | A test tool that issues a real numbered invoice | Removed |

**A request is a row written in the same database transaction as the payment it belongs to.** That
is the whole reliability argument: there is no moment at which the payment exists and the request
does not. Litmind's queue publishes after the commit and can lose a message without a trace, which
is why the request is a row first and a message second.

A worker takes each pending request and calls Numbers ([[api-contract#Issuing]]), and acts on the
answer exactly as [[api-contract#Answers]] says:

- **Issued** (or "already issued, here it is"): the row is marked done with the invoice's id and
  code, and the invoice email is queued.
- **Temporary failure or timeout**: tried again later, with the same key, backing off, for as long
  as it takes. An alert fires when a request has waited more than an hour.
- **Refused**: the row is marked as needing a person, with Numbers' code and sentence, and shown in
  Litmind's admin with a "try again" once the cause is fixed. Nothing is dropped and nothing is
  "created manually".

The idempotency key is the payment's identity: the Stripe invoice id, the PayPal transaction id, the
refund id. See [[api-contract#Idempotency]].

**A request has two parts.** The commercial fact (who bought, what, for how much, when, the
payment's references) stays. **What is carried for Numbers alone, the customer's invoicing data, is
erased from the row once Numbers has answered**: otherwise the table of requests would be the local
copy of fiscal identities this design forbids.

A **reconciliation job** checks every day that each payment has exactly one issued request and each
refund exactly one correction, and that what was invoiced is what was charged. It is the only thing
that catches a whole class of silent divergence.

## What Litmind keeps

Those request rows are also Litmind's **record of sales**: who bought, on which site, what was
charged, in which currency, when, the payment's references, and, once issued, the invoice's id, its
code and its taxable base.

It holds **no fiscal identity of the customer, no tax breakdown beyond that one figure, and no
document**. It is the commercial fact, which Litmind owns anyway. It replaces the local invoice
tables wherever Litmind needs to count or sum in its own database:

| Needs it | Today reads |
|---|---|
| The `revenue` view Grafana draws from | `invoices` joined with `store_payments` |
| The companies desk's "has paid" flag, used to filter and sort in one query | `invoices` |
| The count of a member's invoices on the admin's member page | `invoices` |
| "What we hold about you": whether a member has any billing trace | `invoices` |
| Finding the invoice of a payment when its refund arrives | `invoices` by charge id |
| The AI Studio credit ledger's pointer to an invoice | a local row id |

The taxable base is kept so that revenue can still be drawn net of VAT. **To confirm with the
owner**: it is the one figure of the invoice that Litmind would keep, and the alternative is to draw
revenue with tax included.

## Tax

Litmind stops deciding tax. What goes:

- `getInvoicesIvaPercentage()`, `getInvoicesIrpfPercentage()` and their method getters
  (`user.class.php:5376-5454`), the constants in `config/invoices.config.inc.php`, and the split in
  `invoices.class.php:565-603`;
- the `invoicesIvaMethod` and `invoicesIrpfMethod` columns of the `countries` and `provinces`
  tables, whose values are moved into Numbers' rules;
- both definitions of "has invoicing data", which disagree today. Numbers holds the one that decides
  tax.

Where Litmind needs a tax answer, it asks for a quote ([[api-contract#Quotes]]):

- the **invoicing data form** (`users.class.php:8718-8754`), which shows the member their VAT
  percentage and offers the withholding election only when it is available;
- the admin's warning that a member's present data would tax an old invoice differently
  (`InvoiceCustomerDataService::isTaxesWouldDiffer()`).

Prices are shown tax included and without a breakdown everywhere else, and the amount charged never
depends on the tax, so no price page and no checkout waits on Numbers. If a quote cannot be had, the
invoicing data form says so and still saves the member's data.

Litmind sends countries and provinces by standard codes, not by its own ids.

## Refunds

Litmind moves the money; Numbers records it. See [[corrections]].

- The trigger stays where it is, on Stripe's `charge.refunded` (`stripe.class.php:2119`), so a
  refund made in the Stripe dashboard is recorded like one made from the admin.
- Stripe reports the total refunded so far. Litmind sends **this refund's own amount**, keyed on the
  payment and on what Stripe had given back in all once this refund was made: the event always says
  that figure and does not always name one refund, and it tells a second refund from the first one
  delivered twice. The refund's id travels as a reference when the event carries it.
- The admin's "refund by hand" (`InvoicesAdmin.php:259`), where the money goes back outside Stripe,
  requests the correction itself.
- The payment and refund log lines that `create()` writes today for a negative total are written by
  the code that requests the correction.

## Correcting an invoice's customer data

The admin screen stays in Litmind (`?a=invoices&aa=customer_data`), since it is about a member. It
reads the invoice from Numbers and sends the corrected fields as a correction. The history, with old
and new values, lives in Numbers; `invoices_customer_corrections` and the "send again to Numbers"
button go. `setAsMemberData()`, which writes the member's own invoicing data, stays.

## Reading invoices

| Place | After |
|---|---|
| The member's list, page and PDF (`/payments`, `/invoice/...`) | Asked from Numbers at that moment, by the member's reference, **also when asking for one invoice by its id**: Numbers answers "not found" for an id that is not that member's. An honest "not available right now" when Numbers cannot be reached |
| Old links by local id (`/invoice/<id>`) | Resolved through the reference Numbers keeps for each migrated invoice |
| The invoice email | Sent by Litmind after issuing; the PDF is fetched from Numbers when the email is sent, and "not ready yet" is a retry, not a failure |
| The admin's member page: the member's invoices, the PDF, the refund screen | Asked from Numbers |
| The admin's grids of all invoices and items, the CSV and Excel exports, the printable HTML invoice | **Removed.** Numbers' own interface is the place for all invoices of all sources |
| The data package a member downloads: the CSV and every PDF | Asked from Numbers |
| `SendToNumbers`, `UpdateCustomerInNumbers`, `Numbers\Services\Api` | Removed with old Numbers |
| `CorrectEventAmounts`, a one-off repair tool | Removed |

## Retention

Litmind stops anonymising invoices (`anonimizeInvoices()`, `UserDataAnonimizationService.php:1666`).
It tells Numbers when a member cancels, comes back or asks for erasure, and Numbers applies the
fiscal clock. See [[data-retention]].

Litmind anonymises invoicing data on a 30 June, six years after the cancellation. **The next batch
is due on 30 June 2027**, so Numbers' retention job has to exist before then.

## The language of the document

Litmind builds a PDF in the language of whoever asks for it, and the emailed copy most likely comes
out in English whatever the member reads, because the queue worker has no language. Litmind sends
the member's language with the request, the stored PDF is in it, and another language is rendered on
first request. See [[file-storage#What is stored]].

## Which series a site names

A setting per site, beside the legal identity it already has in `sites.config.inc.php`: the series
for its sales. Today every site names `WEB`. The day Litmind's invoices become the company's, this
setting and the legal texts change together. See
[[issuers-and-series#The day Litmind's invoices become the company's]].

Litmind's own `companyLegalName`, `companyLegalAddress` and `companyLegalId` stop feeding invoices,
and stay for what is Litmind's: the email footer and the texts that use them.

## Deliberate differences from today

The invoices Numbers issues for Litmind are those Litmind issues now, with these exceptions. Each is
a defect in today's code that is not carried over.

| Today | From Numbers v2 |
|---|---|
| The next number is read without a lock: eight duplicate codes so far | Serial by construction |
| A retried Stripe event can issue a second membership invoice | One invoice per payment, whatever is retried |
| A failed `create()` is ignored by three callers: the payment stands and the invoice is lost with a log line | The request survives and is retried or shown |
| A refund's invoice takes **today's** issuer from the configuration | The issuer of the invoice it corrects |
| A refund of an invoice with 0% VAT recomputes the VAT from the member's present data | The original's own rates |
| Only the first refund of an invoice is recorded; a second is dropped | Each refund is recorded |
| A PayPal payment in dollars is invoiced in euros | The payment's currency |
| The year in the code is the year in UTC | The year in Europe/Madrid, like the invoice's date |
| The date printed follows the reader's clock | The date in Europe/Madrid, the same for everyone |
| The emailed PDF is most likely in English | The member's language |
| Each figure is rounded to four decimals on its own, so the three need not add up to the last digit | The VAT and the withholding as today, and the base is what is left, so they always add up. The rehearsal compares every real invoice. See [[tax-determination]] |
| A member whose country has no tax method breaks the webhook | An explicit refusal, shown to a person |
| The history of customer data corrections is never anonymised | Covered by retention |

## Found in Litmind, for the owner to decide

Not defects of invoicing as such, and not changed unless asked:

1. **The invoice can differ from the charge.** Its lines are the plan's prices: a Stripe line with
   no plan counts in Stripe's total and is not itemised, coupons and account balance are ignored,
   and Stripe's own total is never read. A downgrade's credit produces no correction, and later
   invoices paid from that credit are invoiced in full. What the invoice should say in each case is
   for the owner and Victor.
2. **PayPal refunds, disputes and chargebacks produce no correction at all.**
3. **A PayPal banner payment is ignored** when the payer's membership is not paid through PayPal:
   paid, no invoice, no campaign.
4. **Stripe's pending API change** removes the charge from the invoice object. The idempotency key
   chosen here, the Stripe invoice id, does not depend on it; the refund lookup does.
5. **A 21% rate is written into two estimates** that are not invoices: what Apple's prices carry
   (`StorePayment::beforeVat()`) and AI Studio's financial projection. They are left alone.
6. **Worth fixing in Litmind now, before any of this**: the numbering lock and the PayPal currency.
   Both protect the months until cutover.

## Development

Numbers v2 runs on the development machine beside Litmind's own stack, and Litmind's development
configuration points at it (it talks to no Numbers at all today: `NUMBERS_IS_ACTIVE` is off there).
Unit tests use a stand-in for the client; functional tests run against the local Numbers.

## Order of work

Each step is deployable on its own, and production Litmind keeps issuing locally until the cutover.

1. **Requests as rows.** Every caller writes a request in its payment's transaction and a worker
   handles it. The worker still calls the local `create()`. The reconciliation job runs against the
   local tables.
2. **The client.** Signed requests, the answers contract, retries, and the quote on the invoicing
   data form. Working end to end on the development machine.
3. **Shadow.** In production, the worker also sends each request to Numbers v2, which issues it in
   rehearsal. Every pair is compared. See [[migration#Rehearsal in production]].
4. **Reads behind a switch.** Member pages, the email attachment, the admin, the data package.
5. **Cutover.** Numbers becomes the issuer; the local `create()` is switched off. See
   [[migration#Cutover]].
6. **Removal.** The invoice tables and classes, the old Numbers client, the admin grids, the tax
   columns, and Litmind's notes about all of them.

## As built: step 1

In `litmind-web`'s working tree since 2027-01-01, not deployed. Its note is `app/src/Invoices/CLAUDE.md`
there ("Asking for an invoice").

- Every caller asks through `Invoices\Services\InvoiceRequests::request()`; the table is
  `invoice_requests`, one row per payment by its key. The worker and a sweep every minute issue through
  the local `create()`, one at a time, and `create()` marks the request issued in the transaction that
  stores the invoice.
- **None of the callers runs inside a transaction of its payment**, so the request is not in one
  either: it is written where `create()` was called, which is after the payment's own writes. What
  closes that gap is the reconciliation job.
- A refund asks and issues in the same call, because the admin and the next refund read the
  annulment at once. It is keyed on the invoice it annuls, so still one refund per invoice, as today:
  each refund its own correction comes with the client (step 2) and the cutover.
- Issuing one at a time also ends the duplicate numbers among requests; the number is still read
  without a lock of its own.
- The test tool that issued a real invoice (`service_tools`) is removed: nothing calls `create()` but the worker.
- **The admin's list** of the requests (`?a=invoiceRequests`, read only, for whoever may see the invoices) opens on
  those left to a person, each with "Try again", which puts the request back in line for the worker. What a request
  carries of the customer is never shown there.
- **The reconciliation** runs daily from the local tables, over the last seven days and never before the first
  request: each Stripe membership payment, Stripe purchase and PayPal payment has a request for the amount charged;
  no request is left to a person or waiting for over an hour; each issued request has its invoice, for its total;
  no invoice exists without a request; each refunded Stripe purchase has its annulment. It tells the admins the ids
  of what differs and changes nothing. A refund of a membership made in Stripe has no local record but its
  annulment, so it is not held against anything until Numbers is the issuer.
- Still to build in this step: nothing. Not deployed.

## As built: steps 2 to 5

In `litmind-web`'s working tree, not deployed. Its note is `app/src/Invoices/CLAUDE.md` there
("Numbers v2"), and what the owner runs at each step, with its check, is `doc/numbers-cutover.md` there.

- **Who issues is one setting with four values**: `local`, `shadow`, `held`, `numbers`. `held` is the
  cutover's "stop Litmind's worker": Litmind's worker does much more than invoices, so it keeps
  running and issuing is what stops. Requests wait untouched and drain in the mode that comes next.
- **The client** signs every request as the contract says and treats each answer by its class: done,
  not ready yet, temporary (retried on the request's own schedule), refused by a rule (left to a
  person at once, with Numbers' sentence), not found.
- **Shadow.** The payload is built beside the local invoice, at the same moment, and sent after it,
  outside the issuing lock. A daily job reads each twin and records which figures differ, by name.
  Litmind sends a shadow only when it is told its Numbers is a rehearsal, and signs it as one, so
  neither side alone can turn a shadow into a real invoice.
- **Refunds.** Once Numbers issues, each refund is a request of its own, and a refund of a payment
  whose sale was imported finds its invoice in Numbers by the payment's reference. A refund by hand
  is recorded from the admin's page of the member's invoices, once per form.
- **Tax.** In `numbers` the invoicing data form asks for a quote and shows Numbers' rates; with no
  answer in three seconds it says so and keeps what the member had elected.
- **Reads are a second setting**, on at the cutover and never against a rehearsal: the member's list
  and PDF, the email's attachment, the admin's page of a member's invoices (with the refund by hand
  and the correction of customer data), the data package, the count on the member's page. The admin's
  grids of all invoices still read the local tables and go with the removal.
- **Customer signals** are an outbox: the day a member cancelled, came back or asked to be erased is
  written where it happens and sent by the sweep, only to a real Numbers. A one-off records the
  cancellations from before the cutover.
- **The record of sales.** A one-off gives every invoice issued before requests existed its row, so
  that the `revenue` view, "has paid", the count and the personal data probe read one table. The
  view's new definition is a migration applied at the cutover, after that one-off.
- **The reconciliation**, once Numbers issues, also asks Numbers for each issued request's invoice
  and holds its total and currency against what was asked.
- **Still the owner's to decide**: what becomes of the provider's ids kept on a request (Stripe's
  invoice, charge and refund ids) when Numbers anonymises the invoice; the record of sales has no
  retention step of its own.
- Not built: the removal (step 6), which waits a month after the cutover; its list is at the end of
  `doc/numbers-cutover.md`.

## Related

- [[api-contract]]
- [[migration]]
- [[implementation-plan]]
- [[tax-determination]]
