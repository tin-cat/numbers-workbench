# Compliance modules

How a regulation that governs invoicing software is added to Numbers v2 without rewriting it.
Decided 2026-12-30.

## The idea

Numbers v2 has a **core** that issues invoices: it numbers them, decides their tax, renders and
stores their document, and records corrections. The core knows no regulation about invoicing
software.

A **compliance module** adds what one such regulation asks for. Verifactu is the first one that will
exist. A module is **enabled per issuer, from a stated instant**, and can be switched off again
where its own rules allow it (owner, 2026-12-30).

**With no module enabled, Numbers v2 issues exactly what Litmind issues today.** That is the first
release: see [[implementation-plan]]. Verifactu is built at a later stage, see [[verifactu]].

## Where a module takes part

A module is an implementation of one port. The core calls it at fixed points and never asks which
module it is.

| Point | When | What a module may do | Verifactu, as the example |
|---|---|---|---|
| Before issuing | Inside the issuance transaction, before the number is assigned | Check its own requirements and refuse the invoice | Refuse an invoice missing a classification it needs |
| On issuing | Same transaction, once the number exists | Write its own record next to the invoice | The billing record, chained to the previous one, with its hash |
| On the document | When the PDF is rendered | Add elements to it | The QR, the VERI\*FACTU legend, the two totals |
| After commit | From the outbox, with its own states and retries | Anything slow or external | Submission to the AEAT |
| On a correction | When one is asked for | Say which forms of correction exist and how each is expressed | Corrective invoice types, the annulment record; no amending of customer data in place |
| On retention | When data is minimised, anonymised or purged | Constrain what may change | The chain's skeleton survives a purge |
| On switching off | When someone disables it | Refuse, or state what follows | Whatever the regulation says about leaving the system |

As built (the port, with a test module and no real one): the seven points are called by the core.
**On retention** a module is asked before an invoice issued under it is minimised or anonymised; it
does the same to its own records or refuses, and a refusal holds that invoice back and shows on the
health screen. What a module adds to the document is lines of
text so far; a code image such as the QR is added to the port with the module that needs it.

A module keeps its data in its own tables, keyed to the invoice. The invoice has no column that
belongs to a regulation.

Its settings are the issuer's: for Verifactu, the issuer's certificate, the environment it submits
to, and the software's identification.

## What the core guarantees from the first day

These are built before any module exists, because a module cannot add them afterwards:

- **An issued invoice is never edited and never deleted.** What changes later is a new record that
  points at it. See [[corrections]].
- **Numbers are serial, unique and without gaps**, per series. See [[issuers-and-series#The rules]].
- **Invoices of one issuer are generated in the order they are issued**, one at a time. A lock on
  the issuer's row orders them, which costs nothing at fifteen invoices a day and is what a chained
  record needs.
- **Every invoice records which modules it was issued under.** An invoice issued before a module was
  enabled never receives that module's record afterwards: that would be attesting, later, to when it
  was issued.
- **Everything about one issuance commits together**, the module's record included, and whatever
  must happen afterwards is an outbox entry in that same transaction. See
  [[architecture#Everything commits together]].
- **The facts behind a tax decision are stored with the invoice** (country, province, business or
  consumer, the withholding election), not only the percentages, so a module that needs a
  classification can derive it.
- **The fiscal date is the date in Europe/Madrid.**

## What could come after Verifactu

The same shape fits the other regulations of this kind: the mandatory electronic invoice between
businesses, when it arrives, is a document format and a delivery duty; a regional system would be
another record and another submission. Several modules can be enabled for one issuer at once, and
each takes part at the points above independently.

## Related

- [[verifactu]]
- [[architecture]]
- [[issuers-and-series]]
