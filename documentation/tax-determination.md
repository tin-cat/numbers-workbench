# Tax determination

How VAT (IVA) and withholding (IRPF) are decided for an invoice. Ported from Litmind, where the
rules have been in production for years and **have been checked by the gestor** (owner, 2026-09-06).

The task is not to invent tax rules: it is to **port these exactly**, into the one place that
decides them from now on. Litmind keeps none of it and asks Numbers whenever it needs an answer
(owner, 2026-12-30). See [[api-contract#Quotes]].

## The rules as they exist

Three inputs decide everything: the customer's **country**, their **province**, and whether they
have **provided invoicing data**.

### Where the country and province come from

If the customer has invoicing data, the invoicing country and province. Otherwise the profile
country and province. A province setting supersedes the country's where present.

### Whether the customer counts as a business

A customer who has filled in invoicing data is treated as a business; one who has not, as a
consumer. This is doing real fiscal work while looking like a convenience check, so it is a tax rule
and it moves with the others.

Litmind has two definitions of "has invoicing data" that disagree. The one that decides tax today,
and the one ported, is: **name, address, tax id and country are all filled in**. The caller sends
what the customer entered; Numbers applies the test.

### VAT

Three methods, held per country and overridable per province:

| Method | Meaning | Percentage applied |
|---|---|---|
| Do not apply | Never any VAT | 0% |
| Apply to individuals | VAT only for consumers | 21% if **no** invoicing data, otherwise 0% |
| Apply to individuals and companies | Always | 21% |

### Withholding

Two methods:

| Method | Meaning | Percentage applied |
|---|---|---|
| Do not apply | Never | 0% |
| Apply voluntarily | The customer may choose | 15% **only if** they have elected it |

So withholding is the customer's election, where the rules allow the choice.

## How the world is actually divided

Measured against Litmind's country and province tables:

| Group | Countries | VAT | Withholding | Effect |
|---|---|---|---|---|
| **Spain** | 1 | Always | Voluntary | 21% to everyone; 15% withholding if the customer elects it |
| **Europe and neighbours** | 53 | Individuals | Never | 21% to consumers, 0% to businesses |
| **Rest of the world** | 173 | Never | Never | No VAT, ever |

Plus one override by province:

| Provinces | Override |
|---|---|
| Gran Canaria, Tenerife, Fuerteventura, Lanzarote, Gomera, La Palma, Hierro | VAT for individuals only, instead of Spain's "always" |

The Canary Islands sit outside the EU VAT area, so a Canary business is not charged Spanish VAT.
Withholding is not overridden there, so it falls through to Spain's voluntary setting.

**Ceuta and Melilla** are outside the VAT territory as well and have no override: today they are
taxed as the mainland. Ported as it is, and a question for Victor.

## Rules belong to an issuer

The rules above are held as **data, per issuer**, with the date from which each holds: the method of
every country and province, and the two rates. A change of rate is a new dated entry, and an invoice
stores the rates it was issued with.

| Issuer | VAT | Withholding |
|---|---|---|
| Lorenzo Herrera Aznar | As above | As above |
| Litmind Labs, S.L.U. | As above | **Never**: a company's invoices carry no IRPF withholding. **CONFIRM with Victor** |

So the customer's election means nothing once the company issues, and Litmind learns that from the
quote: it shows the option only when the answer says the customer may elect it.

## The quote

One function decides the tax, and both issuing and quoting call it. A quote takes a series and the
customer's facts and answers the rates, whether the customer may elect withholding, and, if lines
are given, the invoice's figures as they would be issued. It writes nothing.

Numbers stores with each invoice **the facts the decision was taken on** (country, province,
business or consumer, the election), not only the percentages. A 0% that was "business in the EU"
and a 0% that was "outside the EU" are then told apart for ever, which the existing data cannot do.

## Rounding

Prices in Litmind include tax, and the amount charged never depends on the customer's tax situation.
The caller sends what was charged for each line; Numbers splits it.

**Today**, in `invoices::computeInvoiceTotals()`: each line's base is the amount charged divided by
`1 + (VAT% - withholding%) / 100`; the bases are added; VAT and withholding are that sum times their
rates; and the total is base plus VAT minus withholding. The four figures are then each rounded to
four decimals on their own when stored. So the stored base, VAT and withholding need not add up to
the stored total by the last digit.

**From Numbers v2:**

- the **total** is the amount charged, exactly;
- **VAT** and **withholding** are computed as today and rounded to four decimals, half up;
- the **taxable base** is what is left: total minus VAT plus withholding.

The figures always add up. Against today's, the base can differ by one unit of the fourth decimal on
some invoices; the replay in [[implementation-plan#Phase 4: migration tooling and rehearsals]]
counts how many before production sees one.

A line keeps its own base at four decimals, as today.

**Four decimals is Litmind's habit, not a rule.** It is kept for the personal issuer's series so
that its invoices stay as they are. The number of decimals is part of an issuer's rule set, the
company's first invoice is the moment to choose two if Victor prefers, and Verifactu's record fields
carry two. See [[verifactu#Open for that stage]].

Rounding is **half up** everywhere (owner, 2026-09-06). See [[money#Rounding]].

## Two defects to fix rather than port

**The null-country crash.** `getInvoicesIvaMethod(): int` returns
`$province['invoicesIvaMethod'] ?? $country['invoicesIvaMethod']`. A customer whose country does not
resolve produces `null` from an `int` return type: an uncaught `TypeError` outside the surrounding
try block, inside the webhook. In Numbers v2 an unresolvable country is an **explicit refusal to
issue**, with a code a person can act on. See [[architecture#Rejecting is the safe default]].

**An inconsistency between the two getters.** VAT uses `??` (null-coalescing), withholding uses `?:`
(falsy). So a province that explicitly set "never withhold" would be **ignored** and fall back to
its country. No province does today, so this is latent. In the port a province override is present
or absent, and "never" is a value.

## Under Verifactu: withholding and the two totals

For the later stage. From the AEAT developer FAQ, section 20:

> En conclusión la retención a cuenta del IRPF o IS que vaya en factura, **no se incluirá en el
> registro de facturación**, ya que no es uno de los elementos constitutivos de la factura de
> acuerdo con la Directiva UE y el art 6 del Reglamento de Obligaciones de Facturación.

Withholding appears on the printed invoice and nowhere in the record, whose `ImporteTotal` is base
plus VAT. So an invoice carrying withholding has two totals:

| | |
|---|---|
| **Invoice total** (the record's, and what the QR carries) | base + VAT |
| **Total to pay** (what the customer pays) | base + VAT - withholding |

The total Litmind stores, and the one Numbers stores, is the **second**. The module derives the
first; it must not send the stored total as the record's.

190 of Litmind's 58,807 invoices carry withholding, 317.54 EUR in all, across 25 customers.

The AEAT recommends the invoice show both, clearly labelled, because a customer who scans the QR
otherwise sees a figure that does not match what they paid. That is a change to the document that
the module makes. There is a tolerance of 10.00 EUR on the record's total, answered with a warning,
which does not apply to some regimes.

## Under Verifactu: the six rows

Also for the later stage, and for Victor. The existing system stores a **percentage**; the record
wants a **classification**, and 21% or 0% does not determine it. Three fields carry it:

**`CalificacionOperacion`**: is this operation subject to VAT, and who accounts for it? The issuer
charging it; the recipient accounting for it (reverse charge); or not subject at all, by an article
of the law or because the place-of-supply rules put it outside Spanish VAT.

**`OperacionExenta`**: when an operation is subject but exempt, on what grounds.

**`ClaveRegimen`**: which VAT regime the operation falls under.

A 0% could be any of: not subject by localisation, exempt as an export, or reverse charge. Three
different records.

| # | Case | Today | The question |
|---|---|---|---|
| 1 | **Spain**, any customer | 21% | Expected the plainest case: subject, not exempt, general regime. Confirm |
| 2 | **Europe**, consumer | 21% | Spanish VAT charged to an EU consumer. The same classification as row 1? Does the one-stop shop apply at our volume? |
| 3 | **Europe**, business | 0% | The important one. **Reverse charge**, or **not subject by place of supply**? Probably depends on whether the customer's VAT number was validated |
| 4 | **Rest of world**, any customer | 0% | **Not subject by localisation**, or an **exempt export**? |
| 5 | **Canary Islands**, business | 0% | Outside the EU VAT area, so IGIC territory. Read FAQ section 23 first |
| 6 | **Canary Islands**, consumer | 21% | Spanish VAT charged to a Canary consumer. Given row 5, the row most worth checking rather than just classifying |

The permitted values are in the AEAT's record design spreadsheet, "Diseños de registro de
facturación", linked from
`sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/informacion-tecnica/disenos-registro.html`.
**Read the codes from there, never from memory or from a summary**, including this one.

Row 3 raises a question the present system does not ask: **are EU VAT numbers validated?** Today the
customer's tax id is free text.

Rows 5 and 6, and Ceuta and Melilla, are worth putting to Victor before the module, because they are
about what is charged today and not only about how it is classified.

## Related

- [[api-contract]]
- [[issuers-and-series]]
- [[litmind-integration]]
- [[money]]
- [[verifactu]]
