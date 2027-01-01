# Migration

Getting from today (Litmind issues its own invoices, old Numbers keeps a mirror and the expenses) to
Numbers v2 holding everything and issuing.

The measured state of the data this plan is built on is in [[source-data-findings]].

## What moves

**Everything, to one place** (owner, 2026-12-30): after the migration no invoice, expense, provider
or balance lives anywhere but Numbers v2.

| What | From | Count when last measured |
|---|---|---|
| Litmind's invoices and their corrections | Litmind's tables, checked against old Numbers | 58,807 |
| Hand-made invoices | Old Numbers, the only place they exist | 78 |
| Expenses | Old Numbers | 1,504 |
| Providers | Old Numbers, where they are called suppliers | 109 |
| Financial balances, annotations | Old Numbers | 226 and 16 |

Every one of them belongs to **Lorenzo Herrera Aznar**. Litmind Labs starts empty.

## Two sources, and what each is for

**Old Numbers says what exists.** Its production instance is complete and up to date and holds
every invoice of every source (owner, 2026-09-06).

**Litmind supplies the content of its own invoices**, because its rows hold what old Numbers never
received, and those rows are about to disappear:

| Only in Litmind | Why it is needed |
|---|---|
| The issuer as printed on each invoice: ten identities across the history | A 2015 invoice shows the 2015 address. See [[source-data-findings#The issuer has had ten identities]] |
| Which invoice each of the 2,895 `WEBANULACION` invoices corrects | A correction that points at nothing is a loose negative invoice |
| Amounts at full precision | Old Numbers stores money in single precision |
| Which invoices were anonymised | See below |
| The payment behind each invoice: Stripe ids, and for PayPal the date and transaction id the PDF prints | The document, reconciliation, and finding the invoice from a late notification |
| The history of customer data corrections | It is part of the invoice's record |
| Litmind's own row id | Old links (`/invoice/<id>`) keep working |

So for an invoice that is in both, Litmind's row is imported and old Numbers confirms it: same code,
same amounts. **An invoice that is in only one of the two is an exception with a written
explanation**, never a silent import or a silent skip.

Production data comes as **backups the owner hands over**. The migration is built and rehearsed on
the development machine and never reads a production system.

## Imported invoices are history that can still be corrected

An imported invoice keeps its code, its date, its figures and its issuer exactly as issued. Nothing
renumbers it, and no compliance module will ever give it a record: it was issued before any was
enabled. See [[compliance-modules#What the core guarantees from the first day]].

It is not frozen, though: a member can still be refunded a sale from before the cutover, and that
refund is a new correction pointing at the imported invoice, in `WEBANULACION`.

It has no stored PDF, because Litmind never stored one. Its file is rendered the first time someone
asks, with the template Litmind uses today, and kept. See [[file-storage#What is stored]].

## The one value that must be exactly right

The starting point of each series: the first invoice Numbers issues continues from the last one
Litmind issued.

Too low duplicates a number. Too high leaves a gap nobody can explain. It is derived, checked
independently against both source systems, and **established by a person**: Numbers refuses to issue
in a series until that is done. See [[issuers-and-series#The rules]].

`WEB` was at 56,012 and `WEBANULACION` at 2,895 when measured; both are derived again from the final
backups at cutover. The hand-made series continues its year-prefixed sequence.

## One invoice per payment, across the cutover

A Stripe or PayPal notification can be delivered again long after the fact. If it arrives after the
cutover for a payment Litmind already invoiced, Numbers must answer with that old invoice and not
issue a new one.

So the import **registers each invoice under the key its payment would be sent with**. Where two
imported invoices claim the same payment (the 88 of January 2026), the first is registered and the
pair is listed. See [[api-contract#Idempotency]].

## Anonymisation has to be applied during the migration, not after

Litmind's `anonimizeInvoices()` blanks the customer's name, address, tax id, phone and email on its
own rows. Nothing has ever told old Numbers. So old Numbers still holds the full personal data of
every customer Litmind has anonymised: a live gap today, and a hazard here, because importing old
Numbers as it is would undo erasures that were supposed to have happened.

Taking Litmind's row for Litmind's invoices already takes the blanked version. Reconcile on it
explicitly: the count of anonymised invoices in Litmind and in Numbers v2 must match.

Two things Litmind's anonymisation misses are put right in the import and listed: the history of
customer data corrections, which keeps names and tax ids of anonymised members, and invoices with no
lines, which it skips.

Decide separately whether old Numbers is purged of that data before it is frozen.

## Reconciliation is the deliverable

The import is the easy part. What makes it reliable is a report that proves it, run after every
rehearsal:

- **Counts** per series and per fiscal year, for invoices; per year for expenses; totals for
  providers, balances and annotations.
- **Sums** of base, VAT, withholding and total per series per fiscal year, and of expenses per
  year, matching the sources exactly. Convert through decimal strings, never through a float. See
  [[money#Migration conversion]].
- **Each invoice adds up**: `base + VAT - withholding = total`. Litmind rounded each figure to four
  decimals on its own, so an imported invoice may be off by one unit of the fourth decimal. Those are
  counted and listed, and nothing larger is tolerated.
- **Series integrity**: for each series, which numbers are missing and which are repeated. **This
  fails today**, with 8 duplicate codes, 24 rows whose code does not match their number, and 106
  missing numbers. Failing is the right outcome; the deliverable is the list, explained.
- **Correction links**: every correction points at an invoice that exists.
- **Issuer identities**: how many invoices carry each of the ten.
- **Anonymisation**: the counts match.
- **Payments**: how many invoices were registered under a payment, and every collision.
- **Rendered PDFs**: a sample of old invoices rendered by Numbers v2 and compared with Litmind's own
  rendering of the same invoices, one from each issuer identity, one refund, one in dollars, one with
  withholding, one PayPal. A template port is a place where a total can quietly shift.

The import is **idempotent and re-runnable**, keyed on the invoice's code within its series, on the
old row id elsewhere, and converges on the same state however many times it runs.

Rehearse on fresh backups until the report comes back clean, exceptions aside, twice in a row.

## Things that will surface

- **The 6,343 invoices printed with the tax id as `ES J39898734`.** Imported as printed. The issuer
  has one real tax id, and the misprint is one of its ten identities.
- **47 invoices with no currency**, all from five days of April 2019. They are **EUR** (owner,
  2026-09-06), set explicitly on the row as a named step with its own line in the report.
- **The 78 hand-made invoices** exist only in old Numbers, with their figures in single precision
  and their lines as JSON. Check each: there are only 78.
- **`suppliers` become `providers`** (owner, 2026-09-06), and the expenses' link moves with them.
- **Old rows hold HTML** in names and descriptions. Imported as they are and escaped wherever they
  are shown.
- **Every Spanish and misspelled column name is dropped here**: `date_emmited`,
  `anullation_invoice_id`, `is_anonimized`, `finantialBalances`. The import's reading side is the
  only code allowed to mention them, and it is thrown away. See [[naming#Misspellings not to inherit]].
- **Expenses have no documents.** Old Numbers never kept them.

### As built: providers and expenses

Built and run on the backup of 2026-12-31 (`app:import:old-books <issuer>`): 101 suppliers became
99 providers, 1,775 expenses were brought, none left out, and a second run brought nothing. Counts
and sums of base, VAT, withholding and total match the old tables year by year, but for one cent:
one base typed with three decimals (37.675) is 37.68 here.

What the old books held and how it arrives, each listed by the old row's id when the import runs:

- **2 suppliers shared a tax id with another**: one provider each. **5 have no tax id** and stay
  without one, which only an imported provider may.
- **128 expenses whose total is not base plus VAT minus withholding** (old Numbers never compared
  them): brought with the figures as typed, the total kept apart. Nothing declared is rewritten.
- **65 expenses whose VAT is no whole rate of their base** (several rates added up in one figure):
  one line with the amounts as they were, at the rate they come to.
- **51 expenses typed with more than two decimals**: rounded to the cent, half up.
- **72 expenses with a deductible percentage of 0**: see decision 61.
- **One supplier's 91 expenses share a one-character code**, and 7 smaller groups repeat a code:
  all brought. **2 have no code** and get `-`; **1 code is longer than 80** and is cut, whole in
  the notes.
- **307 expenses in dollars or pounds** take the ECB's rate of their day (the most recent on or
  before it), since old Numbers kept none.

### As built: balances and notes

Built and run on the backup of 2026-12-31 (`app:import:old-balances <issuer>`): 236 days became
1,236 balances in 7 accounts, the 17 notes were brought, nothing was left out, and a second run
brought nothing. Every day adds up to what it added up to in old Numbers.

- **One account per old column**, in euros (owner, 2026-12-31: every balance was in euros): Stripe and PayPal (payment processors), Bankinter and
  Vivid (banks), Trading (investments), Cash, and "Everything together" for the column that held
  one figure before the accounts were told apart (2022-03-16 to 2022-08-29, then 0).
- **0 meant nothing said**, so an account starts at the first day it held something; from then on
  every day says it, 0 included. Trading starts on 2024-06-19 and holds 0 at the end.
- **1 day has a figure for everything together and figures for accounts besides** (old row 142),
  and **2 days hold an account below zero** (old rows 137 and 163): brought as they were.
- **A note's type is not brought.** Old Numbers has two (12 notes of type 0, 5 of type 1) and its
  code says nothing of what they meant.

### As built: invoices

Built and run on the pseudonymised copies of Litmind's backup (to 2026-06-16) and of old Numbers'
backup of 2026-12-31 (`app:import:old-invoices <issuer> site --application=<api user>`, then
`... <issuer> by-hand --series=<code>`): 58,807 of Litmind's invoices (55,912 `WEB`, 2,895
`WEBANULACION`) and the 78 made by hand were brought, none left out, and a second run brought
nothing. The sums of base, VAT, withholding and total match the old tables per series to the last
decimal. 53,394 payments were registered. Litmind's invoices go first: the hand-made ones printed
no issuer in old Numbers and take the identity in force on their day.

What the old systems held and how it arrives, each listed by the old row's id when the import runs:

- **Brought, not issued**: no number is taken, no compliance module is called, no document is
  made until somebody asks, and the run leaves one entry in the audit trail.
- **The code is what was printed, and the number is read back from the code.** 24 of Litmind's
  rows hold a `number` that is not the one in their code: the code wins.
- **8 codes were printed twice.** Both invoices are brought with their code; the first keeps the
  number and the second has none, so the series still has one invoice per number.
- **The issuer as printed became 9 identities**, each from the first day an invoice printed it,
  beside the one the issuer is set up with. **1 invoice printed no issuer**, like the 78 made by
  hand.
- **82 invoices do not add up** (80 by a ten-thousandth, 2 by a cent) and 4 of the hand-made:
  brought with their figures as they were. **10 have lines that do not add up to their base**,
  **1 of Litmind's and 1 hand-made have no lines**.
- **47 with no currency** arrive in euros. **111 in dollars** take the ECB's most recent rate on
  or before their day.
- **2,189 anonymised** arrive with no customer and marked as anonymised: the same count as in
  Litmind.
- **361 invoices are the second of a payment that already had one**: the first answers for the
  payment, the others are listed. (More than the 88 of January 2026 measured before.)
- **4 hand-made codes are not `yynnn` of their year** (one is `Abono 0001`): brought with their
  code and no number.
- **A correction says what it corrects but not whether it was a refund or a cancellation**:
  Litmind never recorded which.
- **The language of an invoice is its member's language today** (Spanish when the member is gone):
  Litmind never kept it on the invoice.
- The figures of the hand-made invoices, held in single precision, are read to the cent.

### As built: the reconciliation report

`app:import:reconcile <issuer>` holds everything brought to an issuer against the old systems and
fails when anything differs. Each line is **the same**, **differs**, or is **to explain**: what the
old system itself held that way, listed by the old row's id for a person to read. It prints
counts, figures and ids, never a name.

On the copies, after the three imports: 142 lines the same, 14 to explain, none differing.

- **Invoices**, for Litmind and for the hand-made ones apart: the count and the four sums per
  series, counted by each database on its own, and again per series and fiscal year; every invoice
  by its code, moment, currency, figures, lines, the invoice it corrects, issuer as printed and
  whether it has a customer; how many are corrections and how many anonymised; how many printed
  each of the nine identities; how many payments an invoice answers for.
- **To explain, invoices**: 80 whose figures are apart by a ten-thousandth and 2 by more (4 of
  the hand-made); in `WEB`, 108 numbers nobody has below 56,012 (2202, 5758 and 20874 to 20979);
  8 of Litmind's invoices and 4 hand-made with no number; 1 of Litmind's and the 78 hand-made that
  printed no issuer; the 361 second invoices of a payment. The hand-made series has gaps in 2004
  (number 1) and 2005 (1 to 3).
- **Expenses**: every expense by its day, currency, provider and figures to the cent, and the
  count and sums of each year from 2015 to 2026. To explain: the 51 rounded to the cent, the 128
  that do not add up, the 2 providers that became one with another.
- **Balances and notes**: what each of the seven accounts held on each day, and each note by its
  days.

The documents are in the report too: see "As built: the documents".

### As built: where each series starts

Still said by a person, once, typed twice. Two things now stand behind what they type:

- **Numbers refuses any number but the last one it holds.** A series that holds imported invoices
  in the counter year it starts in continues from the highest number among them
  (`starting_point_not_the_last_number` otherwise): lower would give a number twice, higher leaves
  a gap or means invoices are still to be brought. The settings page shows where the series'
  invoices reach, beside the form; it fills nothing in. A yearly series with no invoice of the
  current year starts wherever the person says.
- **Old Numbers' copy of Litmind's invoices is the second witness.** The report holds the codes
  brought from Litmind against the 61,253 old Numbers was told of, one by one. Every code up to
  Litmind's last number is in both, with the same total, but two that old Numbers never heard of
  (`WEB/11/00663`, `WEBANULACION/25/02694`): listed to explain. Old Numbers repeats the same 8
  codes Litmind does.

With the backups in hand the report **differs, as it should**: old Numbers' copy runs to
2026-12-30 (`WEB` up to 58,424, `WEBANULACION` up to 2,931) and Litmind's backup stops at
2026-06-16 (56,012 and 2,895), so 2,448 invoices are still to be brought. No series can be started
from these backups. At the cutover both backups are taken at the same moment, and the report must
show both series ending at the same number in both systems before anybody establishes anything.

Still to build: the history of customer data corrections (Litmind's table holds none in this
backup), Litmind's invoices from 2026-06-17 on (a fresh backup of Litmind).

### As built: the replay

`app:import:replay <issuer>` reads Litmind's copy and stores nothing. For every invoice that is
not a correction it asks two questions apart, under the issuer's tax rules in force that day:

- **The figures.** The total charged is split again by Numbers' arithmetic at the rates the
  invoice applied, and held against the base, VAT and withholding Litmind stored. Litmind kept two
  decimals until 2012, three until mid 2019 and four since, so an invoice is worked out in the
  decimals it carries.
- **The rates.** Numbers decides VAT and withholding from the member as Litmind knows them today
  (invoicing data, countries, provinces, the withholding choice) and holds that against the rates
  the invoice applied. A member may have changed since the invoice, so a difference is listed with
  the direction it went, not counted as an error.

The copy of a Litmind backup now carries what this needs and nothing more: of each member with an
invoice, the ids of their countries and provinces, whether they asked for withholding, and their
invoicing name, address and tax id made unreadable (empty where they were empty); of countries and
provinces, the code and the two tax methods.

Measured on Litmind's data to 2026-06-16, with rule sets built from Litmind's own country and
province tables (18% VAT from 2011, 21% from 2012-09-01, 15% withholding, four decimals):

| | Invoices | |
|---|---|---|
| Ordinary invoices replayed | 55,912 | 2,895 corrections are not replayed |
| Figures the same to the last decimal | 55,833 | |
| Figures one unit of the last decimal apart | 79 | all from 2022 on, with withholding (without it the two ways cannot differ): Litmind rounds each figure on its own, Numbers takes the base as what is left of the total |
| Figures further apart | 0 | |
| Rates as Numbers decides today | 55,161 of 55,911 | 98.7%; between 97.6% and 99.9% in every year |
| VAT charged then, not decided today | 649 | members who filled in invoicing data since (a business abroad today) |
| VAT decided today, not charged then | 3 | one member, 2025 |
| Withholding applied then, not today | 6 | |
| Withholding decided today, not then | 92 | 16 Spanish members who asked for it after those invoices |
| A rate other than the rules' | 0 | so the two dated rule sets are the rates Litmind ever applied |
| No country today | 1 | invoice 23, of 2011: not decided, so not among the 55,911 |

So the rounding difference that will meet production is **one ten-thousandth in the base of some invoices
with withholding** (79 of the 177 issued with it since 2022), and nothing else: the total, VAT and withholding are always Litmind's.

Litmind gives five Canary islands a tax rule and no standard code (Fuerteventura, Lanzarote,
Gomera, La Palma, Hierro). The replay reads them as the province each belongs to (`ES-GC`,
`ES-TF`), which carry the same rule. Litmind will need to send a code for them in Phase 3.

The table of invented cases behind the replay (`ReplayOldInvoicesTest`) is the permanent test the
code rules ask for.

### As built: the documents

Litmind never stored a PDF: it draws one from the row each time. So what is held against Litmind
is not a file but what the document says. The owner's word: the PDF need not coincide exactly.

The reconciliation report takes the first and the last imported invoice of every kind of case
(each issuer identity printed, each currency, each language, a refund, one with withholding, one
with a PayPal payment printed, an anonymised one, one with several lines), draws each document as
anybody asking for it would get it, reads its text back and holds it against Litmind's row: the
code and the date beside their labels, the issuer, the customer, every line, **each figure beside
its own label**, the invoice a refund corrects, the PayPal transaction. Anything else differs and
fails the report, as does a document that cannot be drawn. Nothing drawn is stored.

On the backups in hand: 37 documents of 22 kinds of case from Litmind and 4 of 5 from old Numbers,
all saying what the old rows hold. Drawing them found one defect in the import, now fixed: an
invoice of 2013 whose figures are in whole cents and whose one line is 49.587 was stored with two
decimals and could not be read at all.

The layout is a port of Litmind's own (same measures, same order, the same line breaks). The
words are a design's texts: the rehearsal uses plain ones in English and Spanish. **The real
design's texts are drafted in [[litmind-invoice-texts]] and are the owner's to read**: Litmind's
own wording in Spanish, English, French and Catalan, the only four languages an invoiced member
reads in, with what the draft changes and one difference in how figures are printed.

### As built: the rehearsal on the development machine

`task import:rehearse` does the whole migration from the two copies loaded on the machine, in a
database of its own (`numbers_rehearsal`) that is built anew each time, and times every step:

| Step | Command | Seconds |
|---|---|---|
| The database from the migrations, and its accounts' privileges | `doctrine:migrations:migrate`, `app:database:grant` | 3 |
| What a person sets up: the issuer, its design, the three series, the application, the tax rules from 2011 | `tools/rehearsal/set-up.sql` | 0 |
| Every exchange rate the bank published | `app:rates:fetch --ever` | 5 |
| Litmind's invoices | `app:import:old-invoices rehearsal site --application=<id>` | 175 |
| The invoices made by hand | `app:import:old-invoices rehearsal by-hand --series=HAND` | 0 |
| Providers and expenses | `app:import:old-books rehearsal` | 3 |
| Accounts, balances and notes | `app:import:old-balances rehearsal` | 0 |
| Litmind's invoices again, which must bring none | the same command | 98 |
| The reconciliation report | `app:import:reconcile rehearsal` | 190 |
| The replay | `app:import:replay rehearsal` | 102 |
| The audit trail walked | `app:audit:verify` | 0 |

Under ten minutes in all. The order matters: the rates before anything in another currency,
Litmind's invoices before the ones made by hand (which take the identity in force on their day),
providers before expenses (one command).

The result on the backups in hand (old Numbers to 2026-12-30, Litmind to 2026-06-16):

- **Brought:** 58,807 invoices of Litmind (9 identities made, 53,394 payments answered for), 78
  made by hand, 99 providers, 1,775 expenses, 7 accounts, 1,236 balances, 17 notes. Nothing left
  out. The second run brings 0 and finds 58,807 already there.
- **The report:** 163 lines the same, 15 to explain, 3 that differ. The three are one fact: old
  Numbers' copy of Litmind's invoices runs 2,448 invoices past Litmind's backup. With two backups
  of the same moment they go.
- **To explain, and explained:** two providers that were one; 51 expenses rounded to the cent and
  128 whose total old Numbers never compared with its figures; the 78 hand-made invoices print no
  issuer, 4 of them do not add up, 4 have no number, and their numbering starts at 4 in 2005 and
  at 2 in 2004; in Litmind's, one invoice prints no issuer, 361 are the second invoice of a
  payment, 80 are rounded one ten-thousandth apart, 2 do not add up, 108 numbers of `WEB` were
  never used (2202, 5758, 20874 to 20979), 8 invoices share a code with another and keep no
  number, and 2 codes are unknown to old Numbers' copy.
- **The replay:** as in its own section.
- **The audit trail:** sound, 6 entries (one per import run).

This is one clean rehearsal but for the tail. The plan asks for two in a row on fresh backups:
**what is missing is a backup of Litmind and one of old Numbers taken at the same moment.**

## Rehearsal in production

Before Numbers issues anything real, it issues everything in rehearsal.

Production Litmind keeps issuing locally, as the authority. In addition, every request it handles is
sent to production Numbers v2, which runs for this period on a **rehearsal database and a rehearsal
bucket**, loaded first with an import of fresh backups. Nothing issued there is delivered to anyone,
and with no compliance module enabled nothing leaves Numbers.

Three guards keep the rehearsal and the real thing apart. The rehearsal database **says it is a
rehearsal's**, every request Litmind sends for it **is marked as a shadow**, and Numbers refuses a
request whose mark does not match its database: a wrong setting on either side stops, and issues
nothing. The rehearsal bucket has **no lock**, so it can be dropped. And the comparison report names
invoices by id and field, never by what a customer's name or tax id is.

As built in Numbers: the first guard is `database_kind`, one row that the schema's owner writes once
with `app:database:declare rehearsal` (or `production`) when the database is made, and that the
application can only read; said once, it is not said otherwise. The second is the signed header
`Numbers-Shadow: 1`. The refusal is `403 not_meant_for_here`, for a mismatch and for a database that
says nothing. A person working in a rehearsal sees "Rehearsal" beside the name on every screen, and
the health screen says which the database is. Litmind sends the shadows and compares the pairs
([[litmind-integration#As built: steps 2 to 5]]).

The import runs there as one Job, with the steps and the order of the development machine's
rehearsal. It reads two schemas of Numbers' own server that the owner loads from fresh backups, cut
down first to the tables and columns the imports read, and drops when the report is read. An
account that reads those two schemas and nothing else is the only one that sees them, and they are
in no backup of Numbers: the nightly dump does not name them and the binary log leaves them out.
The same Job runs again at the cutover.

Loading the import first does two things: it rehearses the import on the real machines, and it lets
the refund of an old sale find the invoice it corrects.

**Every pair is compared**: the local invoice and its rehearsal twin must agree on the series, the
issuer, the customer, every line, every figure, the rates and the text of the PDF. The number itself
is not compared, because two systems numbering side by side can order two simultaneous sales
differently. The comparison is a report, and its only acceptable differences are those listed in
[[litmind-integration#Deliberate differences from today]].

It runs until it has seen a full month of renewals, a refund, a PayPal payment, an invoice in
dollars, one with withholding and one to a customer outside Spain. **Then the rehearsal database and
bucket are dropped**, and production starts on an empty database. Numbers has no code that deletes
an invoice, and the rehearsal is not a reason to write any.

This is the proof that invoices will be "exactly as they are now".

## Cutover

**No dual writing, ever.** Two systems assigning numbers from one series is the collision that must
never happen.

Because Litmind's requests are rows handled by a worker, the cutover is a pause of that worker:

1. Stop Litmind's worker. Payments keep succeeding; requests keep accumulating.
2. Make old Numbers read-only and take its final backup. Take Litmind's. Both are kept: they are
   the record of what was imported.
3. Run the import into production Numbers v2, on its empty production database. **The report must
   be clean.** If it is not, stop: nothing has changed for anyone, restart the worker on the local
   path, try another day.
4. Establish each series' starting point.
5. Switch Litmind: its worker now asks Numbers, and the local `create()` is off.
6. Restart the worker. The backlog drains through Numbers.
7. Check the first invoice end to end: its number follows the last local one, its PDF is right, its
   email arrived.
8. Run the reconciliation: every payment since step 1 has exactly one invoice.

Nothing customer-facing is down. Invoice emails are late by the length of the window. The import of
some sixty thousand rows takes minutes; the hour is verification.

The full runbook, with the check before each step, is in [[implementation-plan#Phase 7: cutover]].

## Going back

Up to step 5, trivially: restart the worker on the local path.

After it, Litmind's local path is kept, switched off, for a month. Going back means switching it on
again **with the numbers Numbers reached**, and bringing the invoices Numbers issued in between back
into Litmind's tables. It is possible and it is unpleasant, so the rehearsal exists to make it
unnecessary. After that month the local path is removed and everything is fixed forward.

## Real data on the development machine

The development machine is where the code is written, by people and by AI agents whose working
transcripts leave it. So it does not hold the customers:

- **The build works on a pseudonymised copy**, made by a script the owner runs on a backup: every
  name, tax id, address, email and phone replaced, every figure, date, code and relation kept.
  As built: `tools/pseudonymise_backup.py` in the Numbers repository rewrites the dump file itself,
  with no database, so it runs wherever the backup is and only the copy travels. A value keeps its
  shape (length, capitals, punctuation) and every one of its letters and digits is another; the
  same value is the same value within one copy, also when typed two ways, and the key is made anew
  for each copy and kept nowhere. It refuses a column it has no rule for and leaves out a table it
  has no rules for. Rules exist for old Numbers' five tables and for five of Litmind's (`invoices`,
  `invoices_items`, `invoices_customer_corrections`, `payments` and, of `users`, the id and the
  language alone: every other column of a member is left out); backups copied in one run share a key, so a
  customer who is in both is the same in both. The issuer as printed on Litmind's invoices is
  kept as it is: the import tells the ten identities apart by it. Both imports give the same counts and sums on the copy as on the backup.
- **Real data is loaded only for the rehearsals of the import**, into a schema that is dropped after
  each, and the report that comes out names rows, not people.
- **The scanner's test set** is real documents sent to the reader knowingly. It lives outside every
  repository and outside the directories agents work in.

## What is kept of the cutover

The two final backups are the record of what was imported, and they hold every customer, including
those already anonymised in Litmind. They are **sealed offline, with a date**, and deleted when the
retention period of the last invoice in them has passed. The same question for old Numbers itself is
below.

## Old Numbers is frozen, not decommissioned

When Numbers v2 goes live, old Numbers becomes read-only and stays. If a discrepancy surfaces in two
years it is the only independent witness, and keeping it costs nothing.

## Not part of the migration

The day Litmind's invoices become the company's. It needs no migration: see
[[issuers-and-series#The day Litmind's invoices become the company's]].

## Related

- [[source-data-findings]]
- [[litmind-integration]]
- [[implementation-plan]]
- [[issuers-and-series]]
