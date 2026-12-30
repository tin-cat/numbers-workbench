# Verifactu

The Spanish regulation on invoicing software (RD 1007/2023, developed by Orden HAC/1177/2024), and
how Numbers v2 will meet it: **as a compliance module, enabled per issuer, at a later stage**
(owner, 2026-12-30). It is not part of the first release. See [[compliance-modules]] for the
mechanism and [[implementation-plan]] for the order.

> **Verify the specifics before building against them.** This records our working understanding:
> the regulation as researched on 2026-09-06 against the AEAT developer FAQ (version 1.3, 4 December
> 2025), and the deadline as of 2026-12-30. It is not legal advice. When the stage begins, every
> point is read again against the AEAT's current documents, and the points marked **CONFIRM** are
> checked first.

## When

**Before 6 October 2028, for every taxpayer**, companies and self-employed alike: Real Decreto-ley
43/2026 of 24 November, reflected on the AEAT's own page on 10 December 2026. The dates before it
were 1 January 2027 for those filing corporate tax and 1 July 2027 for everyone else (Real
Decreto-ley 15/2025). **CONFIRM** against the BOE when the stage is planned: the date has moved
twice.

The AEAT encourages adopting early, and a compliant system may be used with full fiscal validity
before the date. Whether starting early binds for the rest of the calendar year is an open question
below, and it decides whether the module can be switched off again once on.

## What the regulation asks of invoicing software

Software that issues invoices is a *Sistema Informático de Facturación* (SIF). A SIF must:

1. **Generate a billing record at the moment of issuance** (*registro de facturación de alta*),
   holding the invoice's identity (issuer tax id, series and number, date of issue), the invoice
   type, the description of the operation, the tax breakdown, the totals, a timestamp, and an
   identification of the SIF itself.
2. **Chain each record to the previous one.** Each record carries the hash (*huella*) of its
   predecessor. The very first record in a chain is flagged `PrimerRegistro: S`.
3. **Never modify a record.** Corrections are made with new records: a *registro de anulación* to
   annul, and a corrective invoice (types R1 to R5) to correct.
4. **Put a QR code on the invoice**, encoding an AEAT verification address carrying the tax id,
   number, date and amount, together with the VERI\*FACTU legend where operating in that mode.
5. **Submit each record to the AEAT** when operating in Verifactu mode. The alternative mode (no
   submission) trades the web service for considerably stricter local integrity, signature and
   event-logging duties. Verifactu mode is the simpler of the two and is the one to build.
6. **Identify itself in every record**: developer tax id, software name, id, version and
   installation number, and whether it is used by several taxpayers.

## How it fits Numbers v2

The core already does what a chained record needs, from the first release: invoices are immutable,
numbers are serial, invoices of one issuer are generated one at a time in order, and everything
about an issuance commits together. See
[[compliance-modules#What the core guarantees from the first day]].

The module adds the rest, at the points the core offers:

| The regulation asks | Where the module does it |
|---|---|
| A record per invoice, chained | On issuing, inside the issuance transaction |
| Fields the core does not need: classification codes, invoice type | Before issuing: an invoice it cannot classify is refused |
| The QR, the legend, two totals when there is withholding | On the document |
| Submission, with flow control and its states | After commit, from the outbox |
| Corrections only by new records | On a correction: it replaces the forms of [[corrections]] |
| Records that survive retention | On retention |

**Each issuer is its own taxpayer**: its own chain, its own certificate, its own first record, and
its own instant from which the module applies. Enabling it for one issuer changes nothing for the
other.

## One system for every application

A taxpayer may run several SIFs under one tax id, each with its own chain (**CONFIRM**, though
nothing here depends on it). That was available and was rejected: with several applications issuing
for one taxpayer, being compliant in each means a chain, a certificate, a responsible declaration
and a deploy per application every time the AEAT changes the specification. One system collapses
that to one of each per issuer, and series stop being a registry several projects must keep in step.

## Why retention lives where the records live

**The hash covers the record's contents.** Litmind's `anonimizeInvoices()` blanks the customer's
name and tax id, the Stripe ids and the lines' titles (which are the record's description of the
operation). Do that to a chained record and it no longer hashes to its own hash: the chain still
verifies structurally, but the ability to prove any of it is gone.

Retention has to live where the chain will live, or it quietly destroys the evidence it was
conserving. That is one of the two reasons Numbers owns retention from the first release. See
[[data-retention]].

## Invoices issued before the module is enabled

They have no hash, were never submitted, and **must never be given one**: generating records for
them afterwards would be manufacturing attestations about when they were issued. That covers the
invoices migrated from Litmind and old Numbers, and equally every invoice Numbers v2 itself issues
before the module is switched on.

| | Before the module | Under the module |
|---|---|---|
| Record and chain | None | A record, linked, with its hash |
| QR | None | Yes |
| AEAT | Never submitted | Submitted |
| Corrected by | The forms in [[corrections#Today, with no compliance module]] | New records only |

The chain of an issuer begins with `PrimerRegistro: S` on the first invoice issued after the
module's instant. Numbering is untouched by it: each series simply continues.

## Answered from the AEAT's own documentation

Researched 2026-09-06 against the AEAT developer FAQ ("Aclaraciones a dudas de los desarrolladores",
version 1.3) at
`sede.agenciatributaria.gob.es/static_files/AEAT_Desarrolladores/EEDD/IVA/VERI-FACTU/FAQs-Desarrolladores.pdf`.

### Order: the requirement is on generation, not submission

The obligation is that records are **generated** in the chronological order the invoices are issued:

> basta con que el sistema SOLO admita la generación de los RFs por el orden cronológico en que se
> encolen, o sea, que la generación de los RF se produzca por la misma secuencia cronológica de
> facturación

That is the constraint in [[architecture#One writer per issuer]], which is why it is built from the
first day.

**Nothing found imposes an order on submission.** Queueing with retries is explicitly normal:

> los RF quedarían "encolados", pendientes de remisión, con reintentos periódicos, como si se
> tratara de una incidencia, sin que ello suponga ningún problema

Keep submission first-in first-out per chain anyway. At fifteen invoices a day it costs nothing,
and it removes a question that would otherwise be asked every time the queue misbehaves.

### Building VERI\*FACTU-only removes two obligations

A system that can **only** operate in VERI\*FACTU mode, as opposed to one that can also run in the
non-submitting mode:

- **Is not required to implement an event log** (*registro de eventos*).
- **Is not required to verify the previous record's chaining before generating each new one.**

Both are worth doing anyway as cheap integrity checks, but as our choice. **Build VERI\*FACTU-only,
and do not add a non-submitting mode**, because adding one later drags both obligations in with it.

### The test environment, and why a live system cannot rehearse

The web service specification ("Veri-Factu_Descripcion_SWeb.pdf", v1.0.3) defines two environments
with identical services: **production** at `www2.agenciatributaria.gob.es` and a **test
environment** at `prewww2.aeat.es`. Both require the qualified certificate. Records sent to the test
environment have no fiscal effect.

A SIF operating against production **cannot produce test invoices**: anything it issues is real and
must be annulled with a further record. So every rehearsal of the module, on the development machine
and in production alike, submits to the test environment. See
[[review-2026-09-06#R1. Shadow mode as designed would issue real invoices]].

### Flow control, which the sender has to honour

Article 16.2 of the order. After each submission the AEAT returns `TiempoEsperaEnvio`, **initially
60 seconds**. The next submission may not be sent until either that many seconds have elapsed **or
1,000 records have accumulated**, whichever comes first, and the value can change with every
response.

So the module's sender is **batching and throttled**, reading the wait from each reply. A naive loop
per record would be refused on its second invoice.

### Response states

Per submission: `Correcto`, `ParcialmenteCorrecto`, `Incorrecto`. Per record: `Correcto`,
`AceptadoConErrores`, `Incorrecto`. A rejected record never exists at the AEAT and is resubmitted;
one accepted with errors exists there with its errors and is corrected by a remedial record. Two
different states, never collapsed. See [[corrections#Under Verifactu]].

### Record identity, and why a number can never be reused

A record is identified by **`Emisor` + `SerieYNúmeroFactura` + `FechaExpedición`**. A second record
with the same identity is rejected as "Registro de facturación duplicado", even after an annulment:
deleting an invoice and reusing its number is explicitly dead. The core already makes that
impossible. See [[corrections#Preventing it at the bottom]].

### Withholding is not in the record

IRPF appears on the printed invoice and nowhere in the record, whose total is base plus VAT. So an
invoice with withholding has two totals, and its PDF must show both. See
[[tax-determination#Under Verifactu: withholding and the two totals]].

## Open for that stage

For Victor and the AEAT's documents, when the stage is planned. None of it gates the first release.

1. **Are consumer invoices ordinary (`F1`) or simplified (`F2`)?** 93% of invoices carry no customer
   tax id. Decides the record's shape, the correction code and the PDF. See [[review-2026-09-06#R4. Ninety-three percent of invoices have no customer tax id, and that decides F1 versus F2|the review, R4]].
2. The six classification rows in [[tax-determination#Under Verifactu: the six rows]].
3. The mapping of our corrections onto types R1 to R5.
4. Whether a duplicate that was delivered to the customer is annulled or corrected.
5. **Does starting to submit early bind for the calendar year?** Decides whether the module can be
   switched off once on. See [[review-2026-09-06#R8. Voluntary early submission may bind us, which would end rollback at cutover|the review, R8]].
6. Whether EU VAT numbers must be validated for reverse charge.
7. Whether a supply of zero value needs an invoice.
8. Whether the one-stop shop matters for EU consumers at this volume.
9. **Software used by two taxpayers.** Numbers will issue for the owner and for the company. Which
   of them is the software's producer, what the "used by several taxpayers" flag must say, and who
   owes whom the responsible declaration.
10. **Invoices Apple and Google issue in the company's name.** The record of an invoice issued by a
    third party is presumably generated by that party's system, not ours. **CONFIRM.**
11. **The amounts' decimals.** Litmind's figures carry four decimals; the record's fields carry two.
    See [[tax-determination#Rounding]].
12. **Each issuer's certificate**: which kind the company needs, its expiry in a calendar, and a
    copy outside the cluster.

## Related

- [[compliance-modules]]
- [[corrections]]
- [[tax-determination]]
- [[data-retention]]
