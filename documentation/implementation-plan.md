# Implementation plan

From nothing to Numbers v2 running in production: issuing Litmind's invoices in the owner's name
exactly as they are issued today, holding everything old Numbers holds, with old Numbers frozen.
From there the company's invoices are a setting, changed on the owner's word.

Written 2026-12-30. Nothing is built yet.

Three rules govern the whole plan.

**Every action on a production system is the owner's hand.** Numbers v2's production database, the
cluster, production Litmind, old Numbers. The plan produces images, manifests, scripts, runbooks and
exact commands; the owner runs them. Work in `litmind-web` follows that repository's own rules for
commits and deploys.

**Numbers issues nothing real before the cutover step that says so.** Until then production Litmind
issues every invoice itself, as today.

**No compliance module is part of this plan.** The first release issues what Litmind issues now.
Verifactu is a later stage with its own plan. See [[compliance-modules]] and [[verifactu]].

## Phases at a glance

| Phase | What | Where | Exit |
|---|---|---|---|
| 0 | Decisions and access | With the owner | The answers that gate later phases are in hand |
| 1 | **Numbers v2, the core** | Development machine | An invoice is requested through the API, issued, rendered, stored, refunded and read back |
| 2 | **Numbers v2, the back office** | Development machine | Expenses, providers, the workbook, statistics, retention, the scanner |
| 3 | Litmind | Development machine, then production | Litmind requests invoices as rows handled by a worker, and can ask Numbers for everything it shows |
| 4 | Migration tooling and rehearsals | Development machine | The report is clean twice in a row on fresh backups |
| 5 | Production infrastructure | Production, the owner's hand | Numbers v2 is up, empty, and a restore drill has passed |
| 6 | Rehearsal in production | Production | Every real sale of the period has a rehearsal twin that matches |
| 7 | **Cutover** | Production | The first real invoice from Numbers follows Litmind's last one |
| 8 | Afterwards | | Removal in Litmind, the company, the other sources, Verifactu |

Phases 1 and 2 are one build; they are split because Phase 3 can start as soon as Phase 1 has an
API. Phase 3's first step does not depend on Numbers at all and starts at once.

### An honest calendar

What cannot be compressed: the owner's decisions in Phase 0, the steps only the owner can run in
Phases 5 to 7, and the rehearsal, which lasts a month by default because a month is what sees every
monthly renewal date.

| | Earliest |
|---|---|
| Build, on the development machine (Phases 1 to 4) | January and February 2027 |
| Production infrastructure and the start of the rehearsal | March 2027 |
| Cutover | April 2027 |

That is a sequence to correct as the first weeks show the real pace, not a promise. Nothing here
races a legal deadline: Verifactu is due before 6 October 2028, and the one dated duty that follows
the cutover is the retention batch of 30 June 2027 (Phase 8).

**The date the company starts issuing Litmind's invoices cannot be earlier than the cutover.** If
that date is already fixed, it fixes this plan too, and it is the first thing to say.

---

## Phase 0: decisions and access

Nothing here is code. Each item says what it gates.

### For the owner

Settled on 2026-12-30: the database is MariaDB, Numbers' own, in its own deployment
([[deployment#The database is Numbers' own]]), and files rely on R2's own encryption, with no key
of ours ([[file-storage#Where]]). The review of that day and what was decided from it are in
[[review-2026-12-30]].

| Decision | Recommendation | Gates |
|---|---|---|
| The web interface's address | Chosen once, before the first passkey. See [[deployment#Addresses]] | Phase 5 |
| Where the second copy of the files goes | Another provider, under credentials Numbers does not hold | Phase 5 |
| May Litmind keep each sale's taxable base | Yes: it is what lets revenue be drawn net of VAT. See [[litmind-integration#What Litmind keeps]] | Phase 3 |
| Fix Litmind's numbering lock and PayPal currency now, ahead of everything | Yes: they protect the months until cutover | Phase 3, step 0 |
| The six things found in Litmind. See [[litmind-integration#Found in Litmind, for the owner to decide]] | One at a time | Phase 3, each its own |
| Which other sites invoice, and in whose name: Moon Village, Photolancers, Starring, HDRJPG, AI Studio | | Phase 8 |
| How long the rehearsal runs | A month | Phase 6 |
| Whether there is a date by which the company must be issuing | | The whole calendar |

### To obtain

- **Cloudflare R2**: two buckets, development and production, both created in the `eu` jurisdiction
  (it cannot be changed afterwards), each with its own token limited to that bucket.
- **An Anthropic API key** for the expense reader. The model it uses keeps what is sent to it for
  thirty days. See [[expenses#Reading]].
- **Turnstile** keys for the web interface's address, and **what sends Numbers' email**.
- **A Sentry project.**
- **A pseudonymised copy of old Numbers and of Litmind's invoice tables** for the development
  machine, made by a script the owner runs on a backup. The real backups are used only for the
  rehearsals of the import. See [[migration#Real data on the development machine]].
- **A read-only key for Stripe's and PayPal's balances**, when that part is built.
- **A set of real expense documents** to measure the reader on. See
  [[expenses#Measured before it is trusted]].
- **How a machine outside the cluster reaches a service inside it** on the private network, so that
  Litmind's servers reach the API. See [[deployment#The two doors]].

### For Victor

Only the first two gate anything before the company issues its first invoice.

1. **A company's invoices carry no IRPF withholding.** Confirm, and confirm nothing replaces it. See
   [[issuers-and-series#Tax rules belong to the issuer too]].
2. **The company's workbook**: the same format as today's, one file per issuer. And whether the
   expenses' documents should come with it. See [[gestor-export]].
3. **Two decimals or four.** Litmind's invoices carry their figures to four decimals. The company's
   first invoice is the moment to carry two, if Victor prefers. See [[tax-determination#Rounding]].
4. **The owner's monthly invoice to the company**: what it must say, and whether it carries
   withholding.
5. **Correcting a customer's data on an issued invoice**, which Litmind does in place today. Whether
   that may continue until Verifactu. See [[corrections#Today, with no compliance module]].
6. Whether the Canary Islands' and Ceuta and Melilla's consumers should be charged what they are
   charged today. See [[tax-determination#Under Verifactu: the six rows]].
7. How Apple and Google are to be invoiced, when it is known.
8. **Expenses with two VAT rates, and purchases with no VAT charged** (another EU country, outside
   the EU): what the export should carry for each. See [[expenses#What an expense is]].
9. **Which published exchange rate** (the ECB's, the Banco de España's). The rule is settled: the
   most recent on or before the day, with its date shown. See [[money#Which rate]].

The questions about classification codes, simplified invoices and correction types belong to the
Verifactu stage. See [[verifactu#Open for that stage]].

### For the lawyer

Numbers will hold customers' data on behalf of two controllers, the owner and the company, and two
new processors appear: Cloudflare (every document) and Anthropic (the expense documents that are
read). The records of processing and the privacy notices that list processors need both.

---

## Phase 1: Numbers v2, the core

On the development machine, beside Litmind's own development stack.

**Before writing against anything external, read its current documentation**: the current stable
Symfony, the WebAuthn library, R2's S3 interface, the Claude API and its PHP SDK. Never from memory.

In order, each step tested before the next is built on it:

1. **The project.** The repository's standard layout (the `new-project-setup` skill); its
   `CLAUDE.md`, with the mechanism this project meets each security and reliability principle with
   and **the rules of [[code-rules]], each with the check that enforces it**; the development stack
   (PHP, the database, a mail catcher, a local S3-compatible store, the virus scanner); the
   hexagonal layout; php-cs-fixer, static analysis and the architecture tests; one command that runs
   every check.
2. **Money.** The value objects, on an established decimal library, tests first. See [[money]].
3. **Issuers and series.** Identity versions, formats, counters, starting points, states. **The
   concurrency test comes here**: many issuances at once, no repeated number and no gap, before
   anything is built on it. See [[issuers-and-series]].
4. **Screens with no window yet.** Tabbydock is being written in a working session of its own
   (owner, 2026-12-30), beside this one. Every screen works as an ordinary page, so the steps below
   do not wait for it; the window goes around them at step 14.
5. **People.** Password, passkey, recovery codes, the break-glass command, Turnstile, permissions,
   grants and scopes, the audit log. Early, because every screen after it sits behind it. See
   [[access-control]].
6. **API users.** Signed requests, nonces, scopes, rate limits, the answers contract and the
   idempotency store. See [[api-contract#Security]].
7. **Tax.** Litmind's rules ported as data per issuer, and the quote. See [[tax-determination]].
8. **Issuing.** The transaction: locks, the number assigned last, the idempotency record, the
   outbox, every refusal with its code. See [[architecture#Everything commits together]].
9. **The queue and the files.** The worker, the file store and its R2 adapter, the hash check. See
   [[file-storage]].
10. **The PDF.** Litmind's present document, ported: same layout, fonts, logo and texts in its
    four languages, rendered and stored, and compared against Litmind's own output for the same
    invoice.
11. **Corrections.** Refund, whole and partial and repeated; cancellation; customer data. See
    [[corrections]].
12. **Reading.** One invoice, a customer's invoices, by reference, the PDF; and the customer state
    signals, recorded.
13. **The module port.** The port and its seven points, with a test module that proves each point
    is called where [[compliance-modules#Where a module takes part]] says. No real module.
14. **The window, and the invoices screens.** Numbers' side of Tabbydock, once its first version is
    there: the rail's menu, the commands, the stored layouts, the issuer in every address and its
    colour. Then every invoice of every series, searched and paged; the hand-made invoice; the
    invoice a third party numbered. See
    [[interface#Our own library, in its own repository, open source]].
15. **Watching it.** Sentry with nothing personal sent, the metrics, the alerts, the health screen
    and the digest. See [[dashboard#Health]].

### Exit: a checklist the owner runs by hand

- Sign in with password and passkey. Use a recovery code once.
- From Litmind's development site, pay a membership in Stripe's test mode. The request row appears,
  the worker delivers it, the invoice exists in Numbers with the next number, the PDF is stored, the
  email arrives with it attached.
- Do the same through PayPal's sandbox.
- Refund part of it, then the rest. Two corrections, each pointing at the original; a third is
  refused.
- Correct the customer's name on an invoice. Old and new are both on record.
- Stop Numbers, make a payment, start Numbers. One invoice, not two and not none.
- Send the same request twice by hand. The second answer is the first invoice.
- Issue a hand-made invoice from the interface.
- Open the member's invoices page in Litmind's development site, served from Numbers.

---

## Phase 2: Numbers v2, the back office

1. **Providers**, with their per-issuer defaults and their usual category. See
   [[expenses#Providers]].
2. **Expenses**, with their document stored as one PDF, checked for viruses, their category, lines
   per rate, and the editing rules. See [[expenses]].
3. **Closing a period.** See [[expenses#Closed periods]].
4. **Financial balances and annotations.**
5. **Exchange rates**, fetched on a schedule, never at issuance, each with its date. See [[money]].
6. **Exports**: the port, Victor's workbook as the first exporter, pinned by its synthetic golden
   file, and the download of a period's documents. See [[gestor-export]].
7. **Statistics**, per issuer, and the quarter. See [[dashboard]].
8. **Retention**: the job that minimises and anonymises on the fiscal clock. See [[data-retention]].
9. **The second copy** of the files, and the backup checks.
10. **The scanner**: capture, the queue, the reader behind its port, the checks that decide what is
    filled in, the review mode, and the measurement on real documents. See [[expenses#Scanning]].
11. **People and API users screens**, the gestor's user, and the audit viewer.

Everything but the scanner is needed at the cutover, because old Numbers stops taking entries that
day. **The scanner may follow the cutover**: without it an expense is typed in, as today.

### Exit

- Enter an expense by hand with a two-page document. Open the document again.
- Scan an invoice from a known provider and one from an unknown one. What was filled in passes its
  checks; what was not is blank and marked.
- Generate the workbook from migrated data and compare it by eye with old Numbers' own.
- Read the dashboard for each issuer.

---

## Phase 3: Litmind

The steps of [[litmind-integration#Order of work]], with where each lands:

| Step | What | When |
|---|---|---|
| 0 | The numbering lock and the PayPal currency, if the owner says so | At once |
| 1 | Requests as rows, the worker, the reconciliation job. The worker still issues locally | At once: it needs nothing from Numbers. In production before Phase 6 |
| 2 | The client: signed requests, the answers contract, retries, the quote | With Phase 1, on the development machine |
| 3 | Shadow sending | Phase 6 |
| 4 | Reads behind a switch: member pages, the email attachment, the admin, the data package | Before Phase 7 |
| 5 | Cutover | Phase 7 |
| 6 | Removal | Phase 8 |

Litmind's notes about invoicing are updated with each step: `app/src/Invoices/CLAUDE.md`, its
architecture document, and the memory note about this project.

---

## Phase 4: migration tooling and rehearsals

On the development machine, against restored backups. See [[migration]].

1. **The import**, re-runnable, for invoices, expenses, providers, balances and annotations.
2. **The reconciliation report.** See [[migration#Reconciliation is the deliverable]].
3. **The starting point of each series**, derived and cross-checked.
4. **A replay.** Every Litmind invoice of the last years is computed again by Numbers from the facts
   on its row, and compared with what Litmind stored: the rates chosen, and each figure. This is
   where the rounding difference is counted before it meets production.
5. **Rendered PDFs** compared with Litmind's, across the cases listed in the migration document.
6. **Rehearsals** on fresh backups until the report is clean twice in a row, exceptions listed and
   explained in a document that outlives the migration.

Exit: a runbook with exact commands, timed, and a report the owner has read.

---

## Phase 5: production infrastructure

The owner's hand throughout. The plan supplies the image, the manifests and the runbook. See
[[deployment]].

1. The `numbers` namespace, its secrets, its network policy.
2. The database, on its volume, with point-in-time recovery to a place outside the cluster switched
   on and checked, encrypted to a key whose private half is the owner's.
3. The production bucket and its rules; the second copy's destination.
4. The web workload, the worker, the scheduled jobs.
5. The public entry for the web interface; the private service for the API.
6. Sentry and the metrics.
7. **A restore drill, performed and timed**: the database to a chosen moment, the files, and one
   document opened.

---

## Phase 6: rehearsal in production

See [[migration#Rehearsal in production]].

1. Production Numbers runs on a **rehearsal database and a rehearsal bucket**.
2. The import runs there from fresh backups. That is the import rehearsed on the real machines, and
   it is what lets the refund of an old sale find its invoice.
3. Litmind's worker sends every request to Numbers as well as issuing locally.
4. Every pair is compared, every day.

Exit: the cases listed in the migration document have all been seen and no pair differs outside the
known list. Then the rehearsal database and bucket are dropped. Numbers has no code that deletes an
invoice, and the rehearsal is not a reason to write any.

---

## Phase 7: cutover

**What is down.** Nothing a customer sees. Litmind keeps taking payments; invoice emails are late by
the length of the window. Old Numbers takes no more entries, for good.

**When.** A quiet weekday morning, Spanish time, the owner at the keyboard with the day clear. Not a
Friday, not the first days of a month, not the end of a quarter.

Every step is the owner's.

| Step | Action | Check before going on |
|---|---|---|
| A week before | Final rehearsal of the import on the development machine, fresh backups | Report clean |
| The day before | Stop the shadow sending. Drop the rehearsal database and bucket. Point Numbers at the empty production database and bucket. Create the first admin, enrol the passkey, create the two issuers, the personal issuer's series and Litmind's API user | Sign-in works; Litmind's signed quote is answered |
| 1 | Stop Litmind's worker | Payments still succeed; requests accumulate |
| 2 | Make old Numbers read-only. Take its final backup, and Litmind's | Both restore, with the expected counts |
| 3 | Load both into the import's scratch schemas and run the import | **Report clean.** If not, stop: nothing has changed, restart the worker on the local path |
| 4 | Establish each series' starting point | Numbers shows, for each, the number that follows Litmind's last |
| 5 | Switch Litmind: the worker asks Numbers, the local `create()` is off | The setting, read back |
| 6 | Restart the worker | The backlog drains |
| 7 | Check the first invoice | Its number, its PDF, its email |
| 8 | Run the reconciliation | Every payment since step 1 has exactly one invoice |
| 9 | Generate the workbook, compare it by hand with old Numbers' last one, send it to Victor with a note that the system changed | |

The two backups of step 2 are kept: they are the record of what was imported.

**Going back.** See [[migration#Going back]].

---

## Phase 8: afterwards

In this order where there is one:

- **The first month**: Litmind's local path stays, switched off. Then step 6, the removal.
- **Before 30 June 2027**: the retention job has taken over Litmind's batch of that day. See
  [[litmind-integration#Retention]].
- **The scanner**, if it did not make the cutover.
- **What was accepted on 2026-12-30 for after the cutover**: expected expenses, balances read from
  Stripe and PayPal, the company's own invoice design and templates by upload, further exporters as
  they are asked for.
- **Litmind's admin onto Tabbydock**, as a piece of work of its own.
- **The company.** Its series are created ahead of time; the change itself is one setting in Litmind,
  on the owner's word. See [[issuers-and-series#The day Litmind's invoices become the company's]].
- **Apple and Google**, when it is known how they invoice.
- **The other sites**, each a series and an API grant.
- **Old Numbers**: kept, read-only. Decide separately whether to purge the personal data it still
  holds of members Litmind anonymised.
- **Verifactu**, as a module, for each issuer, before 6 October 2028. Its own plan, started with a
  year in hand. See [[verifactu]].

---

## Questions that gate a phase

| Question | Gates |
|---|---|
| The date the company must be issuing, if there is one | The calendar |
| Whether Litmind keeps the taxable base | Phase 3, step 1 |
| How Litmind's servers reach the API | Phase 5 |
| The web interface's address | Phase 5 |
| No withholding on a company's invoices | The company's first invoice, not the cutover |

Everything else proceeds while these are open.

## Related

- [[architecture]]
- [[litmind-integration]]
- [[migration]]
- [[deployment]]
- [[decision-log]]
