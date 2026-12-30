# Architecture

> The shape of the system as decided on 2026-12-30, on top of what was settled on 2026-09-06. See
> [[decision-log]] for the reasoning behind each choice and the options that were rejected.

## What Numbers v2 is

The books of every issuer the owner runs: it **issues their invoices**, **records their expenses**,
keeps every document, and produces the workbook each issuer's accounts are presented with.

It is the authority on everything about an invoice (owner, 2026-12-30): the issuer, the series and
number, the tax, the document, its corrections and how long it is kept. The applications that sell
things ask it; they decide none of it.

## The shape

```
   Litmind engine               A person, in the web interface
 (litmind, photolancers,      (hand-made invoices, invoices issued by
  starring, moonvillage)       Apple or Google, expenses, exports)
          |                                   |
          |  the API                          |
          +----------------+------------------+
                           |
                           v
                  +-----------------+
                  |   Numbers v2    |
                  |                 |      issuers
                  |  - decides the tax                Lorenzo Herrera Aznar
                  |  - assigns the number             Litmind Labs, S.L.U.
                  |  - renders and stores the PDF
                  |  - records corrections
                  |  - keeps expenses and their documents
                  |  - owns retention
                  +-----------------+
                     |      |      |
                     v      v      v
               database    R2    compliance modules, per issuer
               (its own)  (files)  (none yet; Verifactu later)
```

## Issuers, series, modules

Three ideas carry the design. Each has its own document.

- **Issuers.** A taxpayer whose books are kept here. Everything fiscal belongs to exactly one. See
  [[issuers-and-series]].
- **Series.** A numbering sequence of one issuer. The caller names the series; Numbers assigns the
  number. See [[issuers-and-series#Series]].
- **Compliance modules.** What a regulation on invoicing software adds, enabled per issuer. None is
  enabled in the first release, and the invoices it issues are those Litmind issues today. See
  [[compliance-modules]] and [[verifactu]].

## Ownership boundary

The single most useful line in this design:

**Source applications own the commercial fact. Numbers v2 owns the fiscal document.**

Litmind keeps knowing that a payment succeeded, for how much, and that a membership runs until a
given date. None of that depends on Numbers being reachable. What Litmind stops owning is the
invoice: the series and number, the customer's fiscal identity, the split between base and tax, the
rules that decide that split, and the PDF.

## No local copies

Source applications hold **no invoice data**: no customer fiscal identity, no tax breakdown, no
document, no mirror and no cache. When Litmind shows a member their invoices, it asks Numbers v2 at
that moment.

- **GDPR becomes tractable.** One copy means one erasure point and one honest answer to a subject
  access request.
- **No state propagation.** With copies, every retention step would have to be pushed to every
  source, and a missed push would be a silent breach.

What Litmind does keep is its own **record of sales**: the payment, what was charged, and the id and
code of the invoice that resulted. That is the commercial fact, and it is what Litmind's revenue
figures are computed from. See [[litmind-integration#What Litmind keeps]].

## Tax is decided in one place

Litmind's prices include tax, and what a customer is charged never depends on their tax situation:
the tax only changes how the charged amount splits. So **the amount charged is a fact Litmind sends,
and the split is Numbers' answer**. There is nothing for the two to disagree about.

Whenever Litmind needs to know anything about tax before an invoice exists (the percentage shown on
the invoicing data form, whether a customer may elect withholding, what an invoice would look like),
it **asks Numbers for a quote** (owner, 2026-12-30). No tax rule and no rate lives in Litmind. See
[[tax-determination]] and [[api-contract#Quotes]].

A quote reads rules and writes nothing, so it does not share the issuance path's lock and stays
available while an issuance is slow.

## Writes are queued in the source, and issuing is one transaction here

Two separate things.

**In Litmind**, an invoice is requested where a payment is recorded, inside webhooks. A blocking
call there would mean that a Numbers outage takes the money, grants the membership and produces no
invoice. So Litmind writes the request **in the same database transaction as the payment**, and a
worker delivers it, again and again until Numbers answers. An outage delays invoices; it never loses
one, and a repeat never issues a second. See [[litmind-integration#Requesting an invoice]].

**In Numbers**, issuing is a single local transaction and the answer is immediate: the invoice with
its number. Nothing slow happens inside the request. Rendering the PDF, storing it, and anything a
compliance module owes an outside party are work queued in that same transaction.

## One writer per issuer

Invoices of one issuer are generated one at a time, in the order they are issued: the issuance
transaction takes a lock on the issuer's row, then on the series row, always in that order.

At the real volume this costs nothing: steady state is fifteen invoices a day, and the busiest
minute in fifteen years had eleven. See [[source-data-findings#Volume]]. It needs no leader election
and no single-consumer queue: several replicas are safe because the database orders them.

It is also the property a chained record needs, which is why it is built now. See
[[compliance-modules#What the core guarantees from the first day]].

- **DDD.** The series is an aggregate whose invariant spans all of its numbers. Do not model each
  invoice as its own aggregate with the numbering as an eventually consistent projection.
- **Kubernetes.** Do not autoscale the issuance path.

## Everything commits together

The threat to durability is not disk failure, it is the partial write. The invoice, its lines, its
number, the idempotency record, any module's record and the queued work that follows either all
commit or none do. One relational database, one transaction, and an **outbox** for everything that
happens afterwards. "Write the invoice and publish an event" across two systems is precisely where
records disappear.

## Nothing slow in a request

Every request answers from the database. Whatever waits on something else is queued and shown as
under way: rendering and storing a PDF, reading a scanned expense with an AI model, sending the
workbook by email, copying files to the second bucket, a module's submission. Each has a state, a
retry policy and an alert, and long work is a step that queues its next step, never a loop that
holds a worker.

The queue is a table in the same database, consumed by a worker: Symfony Messenger on its database
transport, dispatched inside the transaction that causes the work. There is no message broker, and
no queue written by hand.

**A job carries ids, never data.** What it needs it reads when it runs, so no customer's name sits
in a queue, a failed-jobs list or an error report.

## Rejecting is the safe default

An invoice that was accepted but is wrong can only be undone with another fiscal document.
Therefore:

- Validate completely before anything is assigned, and **assign the number as late as possible**.
- Refuse on missing or inconsistent tax input rather than defaulting. An unknown country is a
  refusal, not 0% and not a crash.
- Refuse a series the caller was not granted, one that is closed, and one whose starting point was
  never established.
- Refuse when no exchange rate at all is held for a currency, and say it is temporary. A day with
  no published rate uses the most recent one, see [[money#Which rate]].

Every refusal has a code the caller can act on. See [[api-contract#Answers]].

## Files

Every document is stored in Cloudflare R2 and reached only through Numbers. See [[file-storage]].

## Two doors

People use the web interface; applications use the API. They share the domain and nothing else: not
the firewall, not the credentials, not the session. Both are limited by the same permissions and the
same scopes. See [[access-control]].

## Hexagonal, and where it earns its place

The ports are real, each with an obvious test double: the file store, the PDF renderer, the document
reader (the AI model), the exchange-rate source, the mailer, the accounts' exporters, the
virus scanner, and the compliance modules. The domain names nothing Spanish and nothing vendor-specific; adapters translate
at the edge. See [[naming]].

## Related

- [[issuers-and-series]]
- [[compliance-modules]]
- [[api-contract]]
- [[litmind-integration]]
- [[expenses]]
- [[file-storage]]
- [[data-retention]]
- [[deployment]]
- [[migration]]
