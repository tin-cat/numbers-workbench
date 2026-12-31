# Exports of the accounts

The accounts of **one issuer**, in the form whoever receives them needs.

## Exporters

**An exporter is a format** (owner, 2026-12-30): it takes an issuer's invoices and expenses and
produces a file. There can be several, each an adapter behind one port, and **whoever runs an
export chooses among those available**. Adding one touches nothing else.

The first, and the only one at the start, is **Victor's workbook**, described below and built to
fit exactly what their systems read. Its format is an external contract and does not change: any
change to the layout, the sheet names, the column order, the headers or the cell types can break
their integration silently. A different need is a different exporter, never an edit to this one.

**Victor is a user of Numbers** ([[access-control#The gestor is a user]]): they sign in, choose the
exporter and download the file themselves, and with it, if they want, **the documents of the
period**: every expense's document and every invoice's PDF, named as they ask, in one download.

## One workbook per issuer

The company gets its own workbook (Victor, through the owner, 2026-12-30): two issuers, two files,
the same format. Nothing of one issuer ever appears in the other's.

A workbook holds every invoice of the issuer, whatever its series: those Litmind requested, those
made by hand, those a third party issued in the issuer's name, and every correction, as its own
negative row, as today. And every expense of that issuer.

Generating one needs `exports.run` for that issuer. See [[access-control#Permissions]].

**To ask Victor**: whether the expenses' documents should come with the workbook, now that Numbers
keeps them. See [[expenses#The document]].

## What the current export produces

From `app/export.php` in old Numbers, using PhpSpreadsheet. This is the specification to reproduce.

**Two sheets, named `Ingresos` and `Gastos`, in that order.**

`Ingresos`, columns A to K:

| Col | Header | Content | Type |
|---|---|---|---|
| A | Núm factura | invoice code | string (explicit) |
| B | Cliente | client name | string (explicit) |
| C | CIF/NIF | client fiscal id | string (explicit) |
| D | Fecha emisión | issue date | date |
| E | Subtotal | base | money, currency-formatted |
| F | IVA | | money |
| G | IRPF | | money |
| H | Total | | money |
| I | Concepto | the line item descriptions | string (explicit) |
| J | % IVA | **formula** `=F{row}/E{row}` | percentage formula |
| K | % IRPF | **formula** `=G{row}/E{row}` | percentage formula |

`Gastos`, columns A to I:

| Col | Header | Content |
|---|---|---|
| A | Fecha | |
| B | Código factura | the provider's invoice code |
| C | Proveedor | provider name |
| D | CIF | provider fiscal id |
| E | Concepto | description |
| F | Base | deductible portion only |
| G | IVA | deductible portion only |
| H | Total | deductible portion only |
| I | % IVA | **formula** `=G{row}/F{row}` |

Details that are part of the contract and easy to lose in a rewrite:

- **Header styling**: bold white text on a black fill, across `A1:K1` and `A1:I1`.
- **Column widths** are set explicitly per column. Reproduce them.
- **Rows are ordered by date ascending**, and **a blank row is inserted between months**. Victor may
  well read the file by eye as well as by machine.
- **The percentage columns are live formulas, not values.** They must stay formulas.
- **Text columns are written with an explicit string type**, so a fiscal id like `39898734J` or a
  code like `21001` is never coerced into a number.
- **Expense amounts are the deductible portion**, through `getDeductibleAmount()`, not the gross.
- **A correction is a row of its own with negative figures**, in date order like any other.

## Implementation

The Spanish sheet names and headers above are **literal output strings inside the export adapter**,
never identifiers. The code that builds the report model is English like everything else. See
[[naming#Three boundaries where Spanish is unavoidable]].

An outbound port in the hexagonal sense: the domain produces a report model for a period, an adapter
renders Victor's exact workbook. If the format ever does change, that is a new adapter, kept
alongside the old one, not an edit to it.

**Pin it with a golden-file test, on synthetic data.** The test builds a small set of invented
invoices and expenses, generates the workbook, and asserts it cell for cell against a fixture
produced from the same invented data: types, formulas, widths, styling and the blank-row rhythm.
This is the only mechanism that will keep "the format does not change" true in three years, when
nobody remembers why column J is a formula.

**Never commit a real export as the fixture.** Old Numbers' `app/export/contab-loren.xlsx` contains
real client names and tax ids, and personal data in git history is permanent. The real export is
compared against the old system's real export **once, by hand, during migration rehearsal**. See
[[review-2026-09-06#R9. The golden-file export test would put real customer data in git|the review, R9]].

### As built

The download is built (`app/src/Exports` in numbers-2): the exporter is `TwoSheetWorkbook`, code
`workbook`, and it writes the file itself, without a spreadsheet library. Its output for a set of
invented rows was compared part by part with what old Numbers' library (PhpSpreadsheet 1.18) writes
for the same rows, and those parts are the test's fixtures. Three differences are deliberate:

- An amount in pounds has a pound format. The old export left it unformatted.
- A figure is written as the exact decimal it is, and the value kept beside a formula has
  fourteen decimals, where the old library wrote what a float gave.
- Dates are whole day numbers. They were in the old export too, because it ran in UTC.

The export covers the whole of the issuer's accounts, with a blank row between months, as before.

Sending by email is built as [[#Delivery]] says. The recipient is one address per issuer, with the
language of the letter (English or Spanish), set on the exports page by whoever may change the
issuer, after proving who they are again. Whoever holds `exports.run` sends to it, also after a
fresh proof, and cannot choose another address. The worker makes the file at that moment and
sends it; the page shows it under way and then lists it with the address and the file's hash. The
letter's text names the issuer, the day and the file, and nothing else.

A period's documents in one file are not built yet.

## Delivery

Two ways out:

- **Download**, always available, by whoever holds `exports.run` for the issuer, the gestor
  included. This is the ordinary route: nothing with every customer's name in it travels by email.
- **Send to the gestor by email**, on an explicit button, for when that is what is wanted.

**An export is not kept as a file.** What is recorded is that it was made: the exporter, the issuer,
who asked, when, the recipient if it was sent, and the file's hash. See
[[file-storage#What is stored]].

Constraints on the email path, because it sends client names and fiscal ids to an external address:

- The recipient is **configuration, per issuer**, not typed at click time.
- Every send is **audit logged**: who, when, which issuer, what file hash.
- The issuer and the date are in the filename and the subject, so a resend is never ambiguous.
- Sending is queued, like everything that waits on something else, and shown as under way.
- It is an explicit action with a confirmation, not a side effect of anything else.

## Two settled questions

### Currency

`cellMoney()` writes the raw amount and changes only the cell's **number format**, to a euro or a
dollar symbol depending on the invoice currency. A USD invoice's figures therefore land in the same
Subtotal, IVA and Total columns as the EUR ones, so summing a column adds dollars to euros.

There are 111 USD invoices totalling 1,853.20, so the exposure is small, and Victor may well handle
them by hand. But Spanish books are kept in euros, and Numbers v2 will hold
the exchange rate of every foreign-currency invoice anyway (see
[[money#The exchange rate is part of the invoice]]), so it *could* export converted figures, or
both.

**Decided (owner, 2026-09-06): keep it exactly as it is.** This is a known issue and it is handled
outside the export. Numbers v2 reproduces the current behaviour, raw amount plus a currency number
format, and does not convert.

Worth a comment in the exporter saying so, since it looks like a bug to anyone reading it cold and
the next person will otherwise "fix" it.

### Period

The current export is **all time**, every invoice and expense the issuer ever had, with no period
filter.

**Decided (owner, 2026-09-06): no period filter.** Reproduce the current behaviour. Revisit only if
Victor asks.

## Related

- [[money]] for why amounts must not pass through a float on the way into a cell
- [[issuers-and-series]]
- [[expenses]]
