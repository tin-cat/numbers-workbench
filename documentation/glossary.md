# Glossary

Two vocabularies: the words this design uses for its own ideas, and the Spanish regulatory terms the
documents cannot avoid. Our code uses English names for all of it, see [[naming]].

## Our own words

**Issuer**. A taxpayer whose books Numbers v2 keeps: Lorenzo Herrera Aznar, and Litmind Labs, S.L.U.
See [[issuers-and-series]].

**Identity version**. An issuer's name, printed tax id and address from a given date. Every invoice
keeps the one it was issued with.

**Series**. One numbering sequence, of one issuer. `WEB`, `WEBANULACION`.

**Corrective series**. The series the corrections of another series go to.

**Externally numbered series**. A series whose numbers a third party assigned: the invoices Apple
or Google issue in an issuer's name.

**Compliance module**. What a regulation on invoicing software adds to the core, enabled per issuer.
Verifactu will be the first. See [[compliance-modules]].

**Correction**. Anything that changes what an invoice says after it was issued: a refund, a
cancellation, a correction of customer data. See [[corrections]].

**Quote**. Numbers' answer to "what tax applies here, and what would this invoice look like",
without issuing anything. See [[api-contract#Quotes]].

**Caller**, or **source**. An application that asks Numbers to issue: today, the Litmind engine.

**API user**. A caller's identity in Numbers, with its grants and its keys.

**Grant**. A set of permissions together with where they apply. See
[[access-control#Grants and scopes]].

**Record of sales**. What Litmind keeps of its own: the payment, what was charged, and the id and
code of the resulting invoice. See [[litmind-integration#What Litmind keeps]].

**Provider**. Someone an issuer buys from. Old Numbers called them suppliers.

**Gestor**. The accountant: Victor.

## People and kinds of taxpayer

**Autónomo**. A self-employed person. Their invoices to Spanish businesses may carry IRPF
withholding.

**S.L.U.**, *sociedad limitada unipersonal*. A limited company with a single owner. It pays
corporate tax, and its invoices carry no IRPF withholding.

## Tax

**IVA**, *Impuesto sobre el Valor Añadido*. VAT.

**IGIC**, *Impuesto General Indirecto Canario*. The Canary Islands' equivalent of VAT. The islands
sit outside the EU VAT area, which is why they get their own treatment. See [[tax-determination]].

**IRPF**, *Impuesto sobre la Renta de las Personas Físicas*. Spanish personal income tax. On an
invoice it appears as a **retención**, an amount the customer withholds and pays to the tax office
on the issuer's behalf. We call it `withholding`.

**Base imponible**. The taxable base, the amount before tax. We call it `taxableBase`.

**Cuota repercutida**. The tax charged on that base.

**Devengo**. The moment a tax becomes chargeable. Usually when the service is provided, but an
advance payment brings it forward.

**LIVA**. Ley 37/1992, the VAT law. Article 80 lists the grounds on which a taxable base may be
reduced, which is what the R1 to R5 codes point at.

## Invoicing

**AEAT**, *Agencia Estatal de Administración Tributaria*. The Spanish tax authority.

**ROF**, *Reglamento de Obligaciones de Facturación* (RD 1619/2012). The invoicing rules: what an
invoice must say, when series are required. Older than Verifactu and unchanged by it: Verifactu
governs the software, the ROF governs the invoice.

**Serie y número**. The invoice series and its number within that series.

**Fecha de expedición**. The issue date.

**Factura rectificativa**. A corrective invoice. Not a credit note in the Anglo sense: it is a real
invoice, with its own number in its own series, that corrects another.

**Obligado tributario**. The taxpayer who issues the invoices. Here, each issuer.

## Verifactu

For the later stage. See [[verifactu]].

**RRSIF**, *Reglamento de requisitos de los sistemas informáticos de facturación* (RD 1007/2023).
The regulation that created all of this.

**OM HAC/1177/2024**. The ministerial order developing it into technical detail: field formats, code
lists, the hash algorithm.

**SIF**, *Sistema Informático de Facturación*. Invoicing software. The regulation's term for any
system that issues invoices, and the thing it imposes duties on. Numbers v2 is one; Litmind stops
being one when it stops issuing.

**VERI\*FACTU**. The mode where a SIF sends every record to the AEAT as it is generated. The
alternative keeps the records locally and carries considerably heavier obligations in exchange. We
will build VERI\*FACTU-only, deliberately. See
[[decision-log#29. Build VERI\*FACTU-only, and never add a non-submitting mode]].

**RF**, *registro de facturación*. A billing record: the structured record a SIF generates for each
invoice, chained to the previous one and sent to the AEAT. Not the invoice: the invoice is the
document the customer gets, the record is about it.

**RF de alta**. A record that adds an invoice. Ordinary and corrective invoices are both altas.

**RF de anulación**. A record that withdraws a previous one, for an invoice that should never have
existed because the operation never happened. Rare and narrow.

**Alta de subsanación**. A remedial record correcting internal fields of a previous record. Also
rare.

**Huella**. Literally "fingerprint": the hash over a record's contents, chained to the previous
record's. We call it `hash`.

**Encadenamiento**. The chaining itself.

**Declaración responsable**. The statement that a piece of invoicing software complies, owed by
whoever produces it.
