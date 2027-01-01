# API contract

The surface between the applications that sell and Numbers v2. Today there is one caller: the
Litmind engine. What Litmind does on its side is in [[litmind-integration]].

## The governing rules

**The caller names the series and never proposes a number.** It knows which of its sites sold what;
Numbers assigns the number, and nothing in the API accepts one. See [[issuers-and-series#The rules]].

**The caller sends facts, never conclusions.** Who the customer is and what they told us, what was
sold, what was charged, when, and the payment's references. The issuer, the tax, the totals, the
document and the form a correction takes are Numbers' answers.

**Every write can be repeated safely, for ever.** See [[#Idempotency]].

## What the API offers

Versioned under `/api/v1`. JSON in and out. Money is a decimal string, never a JSON number, see
[[money#Money on the wire]].

| Call | Purpose | Permission |
|---|---|---|
| Quote | The tax situation of a customer in a series, and optionally the full breakdown of an invoice that would be issued. Writes nothing, assigns nothing. | `invoices.quote` |
| Issue an invoice | Issue a new invoice in a named series. | `invoices.write` |
| Correct an invoice | Cancel it, refund it wholly or in part, or correct its customer data. | `invoices.write` |
| Get an invoice | One invoice, by its id **and its customer's reference**. | `invoices.read` |
| List a customer's invoices | Every invoice of one of the caller's customers, with its corrections, paged. Carries the count. | `invoices.read` |
| Find by reference | The invoice for a given payment or other reference: provider, kind, id. | `invoices.read` |
| Get the PDF | The stored document, in a given language, by the invoice's id **and its customer's reference**. | `invoices.read` |
| Signal a customer's state | Cancelled, came back, asked for erasure. Recorded, not obeyed on arrival. See [[data-retention]]. | `customers.signal` |

**Reading one invoice takes the customer's reference as well as the id**, and an id that is not that
customer's answers `404`. A caller showing a member their invoice therefore cannot show them someone
else's by forgetting a check: the check is Numbers'.

**Ids cannot be guessed.** Everything the API names by id uses a random, time-ordered id (UUIDv7),
never a counter.

The permission names are the ones people hold too, see [[access-control#Permissions]]. Expenses,
providers and issuers have permissions for API users as well, and get their calls when an
application first needs them: nothing is exposed that nobody uses.

**There is no delete, and there never will be.** Litmind's `Invoice::remove()` does not survive this
change: see [[source-data-findings#Missing numbers]] for the 106 gaps it left.

## Quotes

Litmind holds no tax rule. Whenever it needs one, it asks (owner, 2026-12-30).

A quote takes the series, the customer facts described below, and optionally the lines of a sale. It
answers:

- the issuer the invoice would come from, with the name, tax id and address to show;
- the VAT rate and the withholding rate that apply to this customer;
- **whether this customer may elect withholding at all**, which depends on the issuer and on where
  the customer is, and is what decides if Litmind shows the option;
- if lines were given: the taxable base, the VAT, the withholding and the total, exactly as the
  invoice would carry them.

It is the same function issuing uses, on the same rules. It reads and writes nothing, takes no lock,
and never fails an issuance by being slow.

Where Litmind uses it today: the invoicing data form, which shows the member their VAT percentage
and offers the withholding election, and the admin screen that warns when a member's current data
would tax an old invoice differently. Litmind shows prices tax included and with no breakdown, so no
price page needs a quote.

## Issuing

What the caller sends:

| Field | What it is |
|---|---|
| Idempotency key | The payment's own identity. See [[#Idempotency]]. |
| Series | The series' id. It decides the issuer. |
| Customer reference | The caller's own id for the customer (for Litmind, the user id). A customer is `API user + reference`. |
| Customer, invoicing data | What the customer entered as invoicing data: name, tax id, address, country, province. Any of it may be missing. |
| Customer, profile | Their name, country and province on the site. |
| Withholding elected | Whether the customer asked for IRPF to be applied. |
| Contact | Email and phone, kept apart from the fiscal identity and dropped first by retention. |
| Language | The language the customer reads, for the document. |
| Lines | Each with a description and **the amount charged for it, tax included**, and the currency. |
| Sold at | When the sale happened. Kept as a fact about the sale. **It is not the invoice's date**, see below. |
| Payment | How it was paid, for the document: for a PayPal payment, the date and transaction id that Litmind prints today. |
| References | The payment processor's ids. See [[#External references, for traceability]]. |

Numbers decides which name and address count as the customer's fiscal identity and whether they
make the customer a business: today's rule (all of name, address, tax id and country are filled) is
a tax rule, and it is ported with the others. See [[tax-determination]].

What comes back is the invoice as issued: its id, code, issuer, dates, every figure, the rates, its
state, and the state of its PDF.

**The invoice's date is the moment Numbers issues it** (owner, 2026-12-30), in Europe/Madrid, and the
year in its code is that date's year. A request delivered late, after an outage or in the backlog of
the cutover, gets the date it is issued on, so within a series dates and numbers always run
together.

**The total of the lines is the amount charged.** Numbers splits it and returns the split; it does
not accept a base, a VAT amount or a percentage from the caller.

## Corrections

One call, three kinds. The caller says what happened; Numbers decides what document that makes,
under the rules the issuer is working with at that moment. See [[corrections]].

| Kind | The caller says | Today's result, with no compliance module |
|---|---|---|
| **Refund** | Which invoice, how much went back (all of it or part), and the refund's own id as the idempotency key | A negative invoice in the corrective series of the original's series, pointing at the original |
| **Cancellation** | Which invoice should never have existed, and why | The same document, for the whole amount |
| **Customer data** | Which invoice, and the corrected name, tax id, address, email or phone | The invoice's customer data is amended, with the old and new values, the author and the time recorded. The invoice and its corrections change together, and a new PDF is stored beside the old |

Rules that hold whatever the issuer's modules are:

- **The amount is this refund's own amount**, not a running total. Stripe reports a cumulative
  figure; Litmind sends the difference.
- **Numbers checks the amount against what is left** on the invoice and refuses more. The caller is
  not trusted for that: it holds no invoice.
- **A correction uses the original's own rates, issuer, currency and exchange rate**, read from the
  original, never recomputed from the customer's present data and never taken from the caller's
  present series.
- **Several partial refunds of one invoice are allowed**, each its own document, until nothing is
  left.

Litmind moves the money; Numbers records the fiscal consequence. See
[[corrections#Who triggers the Stripe refund]].

## Answers

The contract a caller builds its retries on. Every answer that is not a success carries a body with
a stable machine code and a sentence for a person.

| Status | Meaning | What the caller does |
|---|---|---|
| `201` | Done: the invoice or correction was issued | Carry on |
| `200` | A read succeeded. On a write: this key was already used with this same request, and here is the result it had | Carry on, exactly as after `201` |
| `202` | On a PDF only: the file is not stored yet. `Retry-After` says when | Ask again later |
| `400` | The request is malformed | Do not retry. It is a bug in the caller: raise it |
| `401` | The signature or the key is not valid | Do not retry. Raise it |
| `403` | The API user is not allowed this kind of call | Do not retry. Raise it |
| `404` | No such invoice, series or customer **for this caller** | Do not retry |
| `409` | This key was already used with a different request | Do not retry. A bug in the caller: raise it |
| `422` | Understood and refused by a rule: unknown country, series closed, refund larger than what is left. The code says which | Do not retry unchanged. A person has to look |
| `429` | Too many requests. `Retry-After` says when | Retry after that |
| `500` | Something broke in Numbers | Retry the same request with the same key, backing off |
| `503` | Numbers cannot do this right now: database unreachable, maintenance, no exchange rate at all for a currency. `Retry-After` when it is known | Retry the same request with the same key |

Two rules follow. **A caller may retry anything in the last two rows as often as it likes**, because
of the idempotency key. **A timeout is a `503`**: the caller does not know whether the invoice was
issued, and the same request with the same key is how it finds out.

Something outside the caller's scope answers `404`, exactly as something that does not exist: an
API user cannot learn that another's invoice or series is there.

## Identity

An API user is identified by its own key, see [[#Security]]. A customer is identified by
`API user + reference`, where the reference is whatever the caller already uses. So a caller stores
nothing about a customer beyond the id it already has.

Two things in the present arrangement do not survive: `NUMBERS_SOURCE` is `1` in both the litmind
and the moonvillage configuration, and old Numbers receives the user id as `sourceId`, which
identifies no invoice. Here the series says which site sold, and the invoice's id says which
invoice.

## Idempotency

Load-bearing rather than a nicety, because a caller that holds no invoice data cannot answer "did I
already invoice this payment" without asking.

- **The caller supplies the key, and it is the payment's identity, not the request's.** For a Stripe
  sale, the **Stripe invoice id**: every Litmind sale through Stripe is a Stripe invoice, and that id
  survives the Stripe API change that removes the charge from the invoice object. For PayPal, the
  **transaction id**. For a refund, the processor's **refund id**. One choice per kind of payment,
  never changed afterwards.
- **Store the key, a hash of the request, and the id of the invoice it produced**, in the same
  transaction as the issuance. A repeat is answered by reading that invoice as it is now, not a bare
  "already exists" that leaves the caller with nothing to show. **The answer itself is never
  stored**: it carries the customer's name and tax id, keys never expire, and a stored answer would
  outlive the invoice's anonymisation.
- **Unique constraint on `API user + key`.** The database refuses the duplicate. Never
  check-then-insert.
- **A reused key with a different request is a `409`**, not a quiet return of the old invoice.
- **Keys never expire.** A webhook replayed a year later must find its invoice.
- **History counts.** The migration registers each imported invoice under the key its payment would
  have, so a late retry of an old payment finds the invoice Litmind issued before the cutover. See
  [[migration]].

This is not theoretical. In January 2026 a PayPal notification retried against a 500 and created
duplicate invoices for single payments in Litmind; 88 had to be annulled. The incident is in the
Litmind workbench under `issues/2026-01 Repeated invoices issue`. And membership invoices have no
guard of this kind in Litmind today: a retried Stripe event can issue twice. See
[[corrections#Two different duplicates, and only one of them is caught for us]].

## External references, for traceability

Numbers v2 stores the references that came with an invoice, because reconciliation needs them:
walking from an invoice to the payment behind it, and asserting that every refund has exactly one
correction.

**Modelled generically, not as `stripe_*` columns.** Each is `{provider, kind, id}`, owned by the
API user that supplied it. Hand-made invoices have none.

**They are metadata, never part of the fiscal document.** Nothing about an invoice's validity may
depend on a reference resolving.

| Reference | Store? | Why |
|---|---|---|
| Processor invoice id | Yes | The issuance key for Stripe, and the way back to the processor's own list |
| Charge or transaction id | Yes | Finding the invoice from a refund notification |
| Refund id | Yes | The correction's key, and the reconciliation handle |
| Processor customer id | Yes, minimised early | Walking from a customer to their invoices during a dispute |
| The caller's own row id for an old invoice | Yes, on migrated invoices | Old links into Litmind (`/invoice/<id>`) keep working |
| Plan id, subscription id | **No** | Product data. It stays in the source |

**The processor customer id is personal data**: a stable identifier that resolves to a named person
with an email and a card for as long as the processor account exists. It belongs in the minimise
set. See [[data-retention#Four operations, four different clocks]].

## Security

The API is the way invoices are issued in an issuer's name, so a stolen credential is a fiscal
problem, not only a data one.

**Not on the internet.** The API is a service inside the cluster's private network, reachable only
from the hosts of the applications that are allowed to call it. It has no public address and does
not pass through the public entry the web interface uses. See [[deployment#The two doors]].

**API users.** Each calling application is an API user, created by someone holding `users.manage`,
with:

- **permissions**, from the same list people hold;
- **a scope**: the series it may name and, through them, the issuers it can see at all. Anything
  else answers `404`;
- **one or more keys**, each with an expiry, so a new key is added before the old one is retired.

**Signed requests, and no shared secret.** An API user's key is an **Ed25519 key pair**. The
application keeps the private key in its own secret store; Numbers stores only the public key. Every
request is signed over its method, path, query, a timestamp, a single-use nonce, the hash of its
body, **the API user, the key's id and the environment it is meant for**, so a request captured in a
rehearsal cannot be replayed at production. Numbers refuses a signature that does not verify, a timestamp more than a few minutes off, and
a nonce it has already seen.

What that buys: the secret never travels; a captured request cannot be replayed or altered; and
nothing that would let someone call the API can be read out of Numbers' own database or backups.

**Encrypted on the way.** The API is spoken over TLS, on the private network as anywhere: invoices
carry personal data, and that network is shared with other machines.

**A shadow says it is one.** A request sent for the rehearsal is marked as a shadow, the database
Numbers runs on says whether it is a rehearsal's or production's, and Numbers refuses a request whose
mark does not match. See [[migration#Rehearsal in production]].

As built: the mark is the header `Numbers-Shadow: 1`, and it is part of what is signed, so it can be
neither taken off nor put on along the way; a request that is not a shadow carries no such header.
The database says what it is in one row that only the schema's owner writes, once
(`app:database:declare production|rehearsal`). A request that proved its sender and was meant for the
other kind of database is answered `403` with the code `not_meant_for_here`, and so is every request
while the database says nothing; each is counted among the refusals the health screen and the digest
show, because it means a setting is wrong on one side. A stranger is answered `401` as always and learns nothing of it.
The development and test databases say they are rehearsals', so an application under development
sends the mark.

**Limited.** Each API user has a rate limit on writes and a looser one on reads, answered with
`429`. Failed signatures are limited per source address.

**Recorded.** Every call is in the audit log: which API user, which key, what it asked, what was
answered. Never the request's personal data and never a signature. See
[[access-control#What gets audited]].

**Watched.** A stolen key could, within its limit, issue invoices and amend customers' data. A volume
out of the ordinary raises an alert, and what was issued and corrected each day is in the digest the
owner receives. See [[dashboard#The digest]].

**Turnstile never applies here.** It is for the human forms.

The single shared static `Key:` header of old Numbers does not survive: with it, anyone holding the
one key could issue invoices in the issuer's name.

## Consequences of holding no local data

Things that follow from [[architecture#No local copies]] and are designed for in
[[litmind-integration]]:

- **The invoice email** is sent by Litmind, which has the templates, the branding and the four
  languages. It fetches the PDF from Numbers when it sends.
- **The account's invoices page** gains a failure mode and needs an honest "not available right now"
  state.
- **The data package a member can download** asks Numbers, and so returns exactly what is held.
- **The invoice admin moves to Numbers v2**, one admin for all sources. Litmind's admin keeps what
  belongs to a member: their invoices, the refund, the customer data correction.

## Related

- [[architecture]]
- [[issuers-and-series]]
- [[litmind-integration]]
- [[corrections]]
- [[tax-determination]]
- [[access-control]]
