# Decision log

Decisions taken, with the options that were rejected and why. Each entry says what holds now.
Decisions 1 to 42 come from the design session of **2026-09-06**; those the session of
**2026-12-30** changed are written as they stand after it, and decisions 43 onwards are that
session's own.

---

## 1. The system that issues the invoice is the one the regulation binds

**Decided.** Verifactu's duties attach to the act of issuing. The system that assigns the series and
number, dates the invoice, computes the tax and hands the document to the customer is the invoicing
software the regulation means.

The original Numbers was never a candidate: it receives invoices afterwards, asynchronously and with
retries, so records would arrive out of order, late and occasionally not at all. It also holds no
PDF, and the QR must be on the document the customer receives.

---

## 2. One invoicing system for every application and every issuer

**Decided.** Litmind's sites, the other products and the invoices made by hand all issue through
Numbers v2, for whichever issuer they belong to.

**Rejected: each application issuing for itself**, each with its own numbering and, under Verifactu,
its own chain, certificate and responsible declaration. It fails on maintenance: the compliance
surface is the real cost of a regulation like Verifactu, and it would be paid once per application
every time the specification changes.

**Chosen: Numbers v2 is the only system that issues.** Applications become callers. Series are
managed in one place, collisions are impossible by construction, and the numbering race is fixed
once.

---

## 3. Numbers v2 issues, including the PDFs

**Decided, and confirmed by the owner on 2026-12-30: Numbers is the authority on everything about an
invoice.** It assigns the series and number, decides the tax, renders the PDF and **stores it**,
records corrections and owns retention.

The earlier objection (a QR has to be on a PDF that Numbers does not hold) dissolved once Numbers
renders the PDF itself.

---

## 4. Writes are queued in the source, Numbers is authoritative

**Decided.** These are separate axes. Numbers v2 is authoritative for issuance **and** the request
to issue is queued in the source.

Litmind creates invoices inside a Stripe webhook, after the membership's side effects have already
committed. A blocking call there would mean a Numbers outage takes the money, grants the membership
and produces no invoice.

**Chosen:** the source writes the request with a stable idempotency key and delivers it until
Numbers answers. An outage delays invoices; it never loses them. Inside Numbers, issuing is one
local transaction with an immediate answer. This also makes the cutover a pause of a worker, see
[[migration#Cutover]]. The mechanism is decision 39.

---

## 5. Source applications hold no invoice data

**Decided.**

**Rejected: a local read model in each application**, so account pages never depend on Numbers being
up. Rejected by the owner on GDPR grounds, correctly: every copy is a retention leak, every
retention step would have to be pushed and applied everywhere, and a missed push is a silent breach.

**Chosen: no copies, live reads.** The cost is larger than first measured: twenty-two places in
Litmind read its invoice tables, among them the revenue view Grafana draws from. Each has a named
replacement in [[litmind-integration]].

What Litmind keeps is its own **record of sales**: the payment, what was charged, and the id, code
and taxable base of the invoice that resulted. No fiscal identity, no document. That last figure is
to confirm with the owner.

Caching is not forbidden, only bounded: a short-lived non-durable response cache flushed on the
erasure signal would not reintroduce a copy. Do not build it up front.

---

## 6. Numbers v2 owns retention; sources send signals, not commands

**Decided.** The retention clock belongs to the invoice, not to the customer's account, and Article
17(3)(b) GDPR exempts processing required by a legal obligation. "Retained until 30/6/2031, then
erased" is the correct answer to an erasure request, and only the system holding the invoice can
give it.

There is a technical reason too, which becomes load-bearing under Verifactu: a chained record's hash
covers its contents, so anonymising one outside the system that holds the chain destroys the ability
to prove it.

Litmind's existing policy moves across intact. Signals flow inward and are recorded, not obeyed:
**customer cancelled**, **came back**, **erasure requested**.

See [[data-retention]].

---

## 7. Numbers v2 is a rebuild, not an evolution

**Decided.** The original Numbers is a small PHP application with one `.php` endpoint per action,
one shared static `Key:` header, form-encoded POSTs and `float` money columns. That is a mirror's
architecture. It cannot become a system of record by extension.

The valuable thing in the old system is **the data, not the code**. The rewrite's risk is in the
migration. See [[migration]].

Old Numbers is frozen read-only at cutover, never decommissioned.

---

## 8. Kubernetes for deployment and portability, with Numbers' own database in it

**Decided.** The reasons are the deployment process and the ease of moving between clusters, neither
of which depends on scale. At fifteen invoices a day there is no scaling problem.

**It runs in the cluster the owner's other projects run on, `woody-k8s`, in its own namespace,
`numbers`** (owner, 2026-12-30).

**The database is MariaDB, Numbers' own, in Numbers' own deployment** (owner, 2026-12-30). Numbers
shares nothing with Litmind and must be able to run on another server or cluster; that both sit on
one physical machine today is a coincidence.

**Rejected: the database outside the cluster, on a machine of its own**, the September position and
my recommendation, so that moving clusters would be a redeploy. With it inside, moving is a restore
from backup, which at this size is minutes, and the backups live outside the cluster either way. See
[[deployment#The database is Numbers' own]].

---

## 9. Imported invoices never receive a compliance module's record

**Decided.** An invoice issued before a module was enabled has no record and must not be given one;
that would be manufacturing an attestation about when it was issued. This holds for the migrated
history and for everything Numbers v2 issues before Verifactu is switched on.

Imported invoices keep their code, date, figures and issuer as issued. They are not frozen: an old
sale can still be refunded, and that refund is a new correction pointing at the imported invoice.

---

## 10. No delete verb, ever

**Decided.** Litmind's `Invoice::remove()` does not survive. It left 106 gaps in the `WEB` series,
which its own comment warned it would. Corrections are made with new records.

---

## 11. Numbers v2 issues the manual invoices itself

**Decided.** A simple invoice creation flow in Numbers v2 for consultancy work, Tin.cat's occasional
jobs, the owner's monthly invoice to the company and anything else invoiced by hand.

The channel is small (78 invoices in twenty years, see [[source-data-findings#Old Numbers]]) but
once issuing, numbering and PDF rendering exist for Litmind, a form over them is close to free, and
it keeps every invoice of an issuer in one system.

Excel stops being used for invoicing.

---

## 12. The migration takes what exists from old Numbers and Litmind's invoices from Litmind

**Decided.** The production instance of old Numbers is complete and up to date and holds every
invoice of every source (owner, 2026-09-06): it says what exists. Litmind's own rows supply the
content of Litmind's invoices, because they hold what old Numbers never received: the issuer as
printed, which invoice each correction corrects, full precision, the anonymisation state, the
payment's references and the history of customer data corrections (2026-12-30, since the invoices
must now be reproduced and stored, not only counted).

An invoice that is in only one of the two is an exception with a written explanation.

See [[migration#Two sources, and what each is for]].

---

## 13. Money is an exact decimal, never a float

**Decided.** Never a float, never a double, nowhere, including on the wire. `Money`, `Currency` and
`Amount` value objects, immutable, with no operation that rounds implicitly, and a `TaxBreakdown`
that refuses to exist unless `taxableBase + vat - withholding == total` exactly.

**Revised (owner, 2026-12-30):** stored as `DECIMAL(18,4)`, which is exact, and computed with an
established decimal library, where it was first an integer of minor units with a scale beside it.
How many decimals an invoice uses is its issuer's rule.

Full detail in [[money]].

---

## 14. Litmind triggers the Stripe refund, Numbers v2 issues the correction

**Decided.** The source application moves the money; Numbers v2 records the fiscal consequence. A
refund in Litmind is never only a refund (it cancels the ad, revokes the membership, sends the
email), and giving Numbers the Stripe keys of every source would let a Numbers compromise move
money.

**Order matters and is not symmetrical**: refund first, record second. A refund without its
correction is a recoverable gap; a correction without its refund is a permanent document about
something that never happened.

The trigger stays on Litmind's existing `charge.refunded` handler rather than moving to the admin
button, so that a refund made by hand in the Stripe dashboard is recorded too.

Full detail in [[corrections]].

---

## 15. The gestor export is an external contract, one workbook per issuer

**Decided.** The Excel workbook Victor integrates does not change: two sheets, `Ingresos` and
`Gastos`, the exact columns, headers, widths, styling, the blank row between months, and the
percentage columns as live formulas.

**Each issuer has its own workbook** (Victor, through the owner, 2026-12-30).

Pinned with a golden-file test on synthetic data (decision 42). Downloadable always, emailable on an
explicit button with the recipient in configuration and every send in the audit log.

Full detail in [[gestor-export]].

---

## 16. Multi-currency from day one: EUR and USD

**Decided.** Not a later feature. 111 of Litmind's invoices are USD, issued continuously since May
2019.

The parts that matter are what surrounds the currency field: the exchange rate is **captured at
issuance and stored permanently**, rates are fetched on a schedule so issuance never waits on an
outside service, and a correction uses the rate of the invoice it corrects. **Revised (owner,
2026-12-30):** a day with no published rate uses the most recent one, and the date of the rate used
is recorded and shown wherever a rate was applied; only a currency with no rate at all is refused. See decision 34 and [[money#Currencies]].

---

## 17. Payment processor references are stored, generically and with a retention class

**Decided.** Numbers v2 keeps the processor's invoice id, the charge or transaction id, the refund
id and the customer id, because reconciliation needs them.

Three constraints. They are generic `{provider, kind, id}` references rather than `stripe_*`
columns. They are **metadata, never part of the fiscal document**. And plan and subscription ids are
**not** stored: those are product data and stay in the source.

The **customer id is personal data** and belongs in the minimise set, unlike the ids of a single
transaction.

Full detail in [[api-contract#External references, for traceability]].

---

## 18. The 47 currency-less invoices are EUR

**Decided (owner, 2026-09-06).** 47 invoices from a five-day window in April 2019 have no currency,
totalling 212.81. The window closes a week before the first USD invoice, so the column was very
likely added while USD support was being built and these were never backfilled.

They are imported as EUR, set **explicitly on the row** during the migration rather than defaulted
at read time.

---

## 19. Argon2id for password storage, not PBKDF2

**Decided.** PBKDF2 is the FIPS-compliance answer, not the best-available one: it is cheap to
accelerate on GPUs. Argon2id is memory-hard, is OWASP's first recommendation, and PHP supports it
natively. Parameters in decision 36.

Alongside it: throttling, a token on every form (which Litmind's admin lacks and this must not
repeat), and no self-service password reset. The second factor is decision 22.

Full detail in [[access-control]].

---

## 20. Named permissions, held through grants with a scope

**Decided.** No role hierarchy: with a handful of users it hides who can do what. Users hold named
permissions; `admin` short-circuits the check rather than being stored as the full set, so a
permission added in 2028 is held by admins automatically.

**Since 2026-12-30 a permission is held through a grant**: a set of permissions together with where
they apply (which issuers, which providers and, for an API user, which series). The same list and
the same mechanism serve people and API users. What lies outside a scope answers like something that
does not exist.

**`lorenzo` holds `admin`.** The first admin is created by an interactive console command at
deployment, never by a seeded password.

Invariants that make `users.manage` safe enough to grant: **nobody grants what they do not hold, nor
a wider scope than their own**, and **the last admin cannot be removed**, enforced in the domain.

And the part that matters most: **no permission deletes an invoice, edits what it was issued with,
changes a number or reaches around a compliance module.** The permission system controls access,
never the guarantees.

Full detail in [[access-control#Permissions]].

---

## 21. Server-rendered Twig with Symfony UX, Bootstrap 5 and Tabler

**Decided.** The interface is forms, tables and a few workflows, which is what server-rendered HTML
is best at. Turbo gives near-SPA navigation, Stimulus covers the interactive parts, Tabler supplies
the sidebar, tables, tabs and form components already assembled.

**Rejected: a React or Vue SPA.** It would require exposing the whole domain through a second API
surface purely so the interface can draw a table.

**Rejected: Tailwind**, which ships no components.

**Rejected: EasyAdmin**, on fit rather than quality. Issuing, refunding, scanning an expense and
generating the workbook are workflows with domain rules, not entity forms.

Assets through AssetMapper, so there is no Node toolchain in the container image.

Full detail in [[interface]].

---

## 22. A passkey after the password, required for everyone

**Decided (owner, 2026-12-30).** Sign-in is a strong password and then a passkey (WebAuthn).
Several passkeys per person, so one lost device is not a lockout.

**Rejected: SMS codes through Twilio Verify**, which was the September decision because Litmind
already ran it. SMS is the weakest of the common second factors, and it put an outside service in
the path of every sign-in. A passkey cannot be phished and depends on nobody.

**Recovery is not optional.** There is one admin. So: single-use recovery codes generated at
enrolment and stored hashed, plus a break-glass console command that clears a person's passkeys,
in the audit log.

A passkey belongs to the address it was made on, so the web interface's address is chosen once.

Full detail in [[access-control#Passkeys]].

---

## 23. Cloudflare Turnstile on the forms a stranger can reach

**Decided.** The content security policy explicitly allows `challenges.cloudflare.com` for script
and frame, and the behaviour when Cloudflare cannot be reached is configured rather than accidental:
it fails closed (decision 26).

**Revised (owner, 2026-12-30):** not on the forms of someone already signed in, where it was first
on every form. There a token and a passkey already do the work, and failing closed would make every
save depend on Cloudflare.

Never on the API.

Full detail in [[access-control#Turnstile]].

---

## 24. A statistics dashboard as the home page

**Decided.** Panels of current position, yearly trends and period-over-period comparisons, **per
issuer**, for those holding `statistics.read`. Users without it land on their first permitted
section rather than an empty page. Charts with Chart.js.

The design content is in the traps: **corrections must net rather than add**, **currencies cannot be
summed** so aggregates convert at each invoice's own stored rate, **partial periods must compare the
same day range**, **money must not become a JSON number** on the way to a chart, **issuers are never
added together** unless the screen says so, and aggregates happen in SQL.

Retention does not break any of it: minimisation strips identity, not amounts.

Full detail in [[dashboard]].

---

## 25. Expense editing follows `expenses.write`, and suppliers become providers

**Decided (owner, 2026-09-06).**

`expenses.write` covers **editing and deleting the entries a user created themselves**; amending
someone else's requires `admin`. So an expense records who entered it. This does not touch invoice
immutability: an expense is a bookkeeping entry about someone else's invoice.

**Providers, not suppliers**, everywhere: interface, domain, database and API.

---

## 26. Turnstile failure and the export questions

**Decided by the owner, 2026-09-06.**

**Turnstile fails closed, everywhere.** If the challenge cannot be verified the submission is
refused and says so, with the form's contents preserved. One emergency lever: an environment flag
disabling Turnstile, requiring shell or deploy access to set, loudly visible while active, and
audited.

**No period filter on the gestor export.** Reproduce the current all-time behaviour.

**USD stays unconverted in the export.** A known issue, handled outside the export. See
[[gestor-export#Currency]].

The deadline this decision once fixed (1 July 2027) no longer holds: see decision 46.

---

## 27. English everywhere in code, Spanish only at the boundaries

**Decided (owner, 2026-09-06).** Class names, properties, variables, database tables and columns,
API fields, configuration keys and enum cases are all English. Nothing Spanish is inherited from the
systems being replaced.

Three external contracts define their own vocabulary and are not ours to rename: **the AEAT's XML**
(when the Verifactu module exists), **Victor's export**, and **the old databases read during the
migration**. Each is confined to its adapter.

The migration is also the moment to drop the typos both source schemas carry.

Full mapping in [[naming]].

---

## 28. php-cs-fixer with `@Symfony`, minus the concatenation spacing

**Decided (owner, 2026-09-06).** The `@Symfony` ruleset, with `concat_space` overridden to `none`:
`"a".$b."c"`, never `"a" . $b . "c"`, matching the house style across the owner's other projects.

Only that rule is carried across. Indentation stays at `@Symfony`'s four spaces.

Config in [[naming#Coding standard]].

---

## 29. Build VERI\*FACTU-only, and never add a non-submitting mode

**Decided 2026-09-06**, from the AEAT developer FAQ, for the stage in which the module is built. A
system that can only operate in VERI\*FACTU mode is **not required to implement an event log**, and
is **not required to verify the previous record's chaining before generating each new one**. Both
obligations attach only to systems that can also run without submitting.

**Do not add a non-submitting mode later**, because it drags both obligations in with it.

---

## 30. Submission order: first-in first-out by choice, not by requirement

**Answered 2026-09-06**, for the Verifactu stage. The regulation requires records to be
**generated** in the order the invoices are issued, which the core guarantees from the first
release. Nothing found imposes an order on **submission**, and the FAQ treats a queue with periodic
retries as normal.

Keep it in order per chain regardless. At fifteen invoices a day it costs nothing.

---

## 31. Duplicate prevention is structural, at three levels

**Decided 2026-09-06**, on the owner's instruction to prevent duplicate invoicing "from the very
bottom of the system".

1. **Serialised numbering**: the issuance transaction locks the issuer's row, then the series row.
2. **Unique constraints** on `(series, number)` and `(issuer, code)`, so the database refuses a
   duplicate even when the application is wrong.
3. **Idempotency on the payment's identity**, so a retry returns the original invoice.

The first two make duplicate codes impossible; the third makes duplicate invoices of one sale
impossible. The third is the one that would have prevented the January 2026 incident.

---

## 32. What a correction is depends on the issuer's rules at that moment

**Decided.** A caller says what happened: a refund, a cancellation, a correction of customer data.
Numbers decides the document.

**With no compliance module** (2026-12-30), the documents are today's: a negative invoice in the
corrective series, and customer data amended in place with its history.

**Under Verifactu** (researched 2026-09-06, section 17 of the AEAT developer FAQ) there are five
cases, the test for annulment is whether the operation was real, a rejected record and one accepted
with errors are different states, and customer data is corrected with a corrective invoice.

See [[corrections]].

---

## 33. Tax determination is ported from Litmind, not invented

**Decided (owner, 2026-09-06).** Litmind's VAT and withholding rules have been in production for
years and **have been checked by the gestor**. They are the specification.

Three inputs: country, province, and whether the customer has provided invoicing data. Spain charges
21% to everyone with withholding at the customer's election; 53 European countries charge consumers
only; 173 others never; the seven Canary Island provinces override Spain.

Two defects are fixed rather than ported: the null-country `TypeError`, which becomes an explicit
refusal, and the `??` against `?:` inconsistency between the two getters.

Where the rules live and who may ask is decision 48. Full detail in [[tax-determination]].

---

## 34. Foreign currency: figures stay in the invoice's currency, the rate is stored

**Decided (owner, 2026-09-06).** A USD invoice carries its base, tax and total in USD. No second set
of figures in EUR.

**The exchange rate to EUR at the time of the invoice is stored on the invoice**, which is what
makes this safe: if a euro figure turns out to be needed anywhere, it is derivable exactly from a
rate captured at the right moment.

Rounding is **half up**, the ordinary Spanish VAT convention.

See [[money]].

---

## 35. Under Verifactu, withholding is not in the record, and that means two totals

**Answered 2026-09-06** from AEAT developer FAQ section 20, for the Verifactu stage.

The record's total is base plus VAT and **does not subtract the withholding**. So an invoice
carrying IRPF has two totals: the invoice's (what the record and the QR carry) and the one to pay.
The total Litmind stores, and the one Numbers stores, is the second. 190 invoices, 317.54 EUR, 25
customers.

The AEAT recommends the invoice show both. That is a change the module makes to the document. See
[[tax-determination#Under Verifactu: withholding and the two totals]].

---

## 36. Argon2id parameters and the Symfony version

**Decided (owner, 2026-09-06).** Argon2id at **m = 19456 KiB, t = 2, p = 1**, the OWASP starting
point, with `migrate_from` so raising them later costs nothing.

Symfony: **the most modern stable release**, not the previous LTS. The tradeoff accepted with it is
a shorter support window and therefore a more frequent upgrade cadence.

---

## 37. The two kinds of duplicate are different problems

**Clarified 2026-09-06.**

**Same code**, two invoices sharing a series and number: 8 in Litmind's data, from the numbering
race. Loud: anyone comparing codes sees it, and under Verifactu the AEAT rejects the second.

**Same sale**, two validly numbered invoices for one payment: the 88 from January 2026. Silent:
nothing looks wrong, and only we can catch it.

Serialised numbering and the unique constraints close the first. **Only idempotency closes the
second**, which is why the caller's key identifies the *payment* rather than the request (decision
53).

See [[corrections#Two different duplicates, and only one of them is caught for us]].

---

## 38. Rehearsal never touches what is real

**Decided.** The rehearsal in production runs on its own database and its own bucket, which are
dropped afterwards (2026-12-30): Numbers has no code that deletes an invoice, and a rehearsal is not
a reason to write any.

Under Verifactu, a live system cannot produce test invoices at all: every rehearsal of the module
submits to the AEAT's test environment (2026-09-06). See [[migration#Rehearsal in production]] and
[[verifactu#The test environment, and why a live system cannot rehearse]].

---

## 39. Litmind requests invoices as rows written with the payment, and reconciles

**Decided 2026-09-06, made precise 2026-12-30.** Litmind's queue publishes after the commit and can
lose a message without a trace. The request for an invoice is therefore a **row written in the same
transaction as the payment**, handled by a worker that retries until Numbers answers, and a daily
reconciliation asserts that every payment has exactly one invoice and every refund one correction.

See [[litmind-integration#Requesting an invoice]].

---

## 40. PayPal is a first-class payment source

**Decided 2026-09-06.** Around a tenth of invoicing is paid through PayPal. Its transaction id is an
idempotency key, its notification is a trigger, and the reconciliation covers it.

---

## 41. An issuer's identity is versioned, and every invoice keeps its own

**Decided 2026-09-06, generalised 2026-12-30.** The history carries ten identities of one issuer,
none of them in old Numbers. An issuer's name, printed tax id and address are a dated version; an
invoice stores the version it was issued with. The ten are imported as printed.

See [[issuers-and-series#An issuer's identity changes, and invoices remember]].

---

## 42. The export's golden file is synthetic

**Decided 2026-09-06.** No real export is ever committed as a fixture: it would put customers' names
and tax ids in git history for ever.

---

## 43. Two issuers, and everything fiscal belongs to exactly one

**Decided (owner, 2026-12-30).** Numbers v2 keeps the books of Lorenzo Herrera Aznar (self-employed)
and of Litmind Labs, S.L.U. Series, invoices, expenses, balances, the workbook, the statistics and
the compliance modules each belong to one issuer. People, API users and the providers directory are
shared, each user limited to the issuers it is granted.

**Rejected: a second installation of old Numbers for the company**, proposed as a stopgap. The owner
chose to build v2 now, with Litmind moved onto it under the personal issuer first.

See [[issuers-and-series]].

---

## 44. The caller names the series; Numbers assigns the number

**Decided (owner, 2026-12-30).** A series belongs to one issuer, so naming a series chooses the
issuer. Litmind knows which of its sites sold what and sends the series; it never proposes a number.

**Rejected: Numbers choosing the series from who is calling**, with the change to the company made
by a switch inside Numbers. The owner preferred that the application say it. What keeps that safe:
an API user may only name the series it was granted, and **a correction's series is never chosen**:
it is the corrective series of the invoice being corrected.

That last rule is what sends the refund of an old sale to the old sale's issuer, as Victor asked.

---

## 45. Invoices a third party issues in an issuer's name get an externally numbered series

**Decided 2026-12-30**, from the owner's proposal that Apple's and Google's invoices have their own
series. One series per third party, in which Numbers records the number printed on the document,
refuses a repeat and never allocates one. The invoicing regulation asks for exactly this (article
6.1.a of RD 1619/2012).

How Apple and Google will invoice is not known yet; the structure is ready for it.

---

## 46. Verifactu is a compliance module, per issuer, and not part of the first release

**Decided (owner, 2026-12-30).** The first release issues what Litmind issues today. Verifactu is
built later, as a module that is enabled per issuer and can be switched off where its own rules
allow. The core carries from the first day what a module cannot add afterwards: immutability, serial
numbering, one writer per issuer, one transaction with an outbox.

**What changed since September**: the deadline moved to before 6 October 2028 for every taxpayer,
and the company made multi-issuer invoicing the urgent matter. The September plan built everything
around the chain; this one builds around the invoice and leaves the chain a place.

See [[compliance-modules]] and [[verifactu]].

---

## 47. Litmind moves to Numbers v2 before its invoices become the company's

**Decided (owner, 2026-12-30).** Litmind's invoices stay in the owner's name, in `WEB`, exactly as
today, until the owner says otherwise. The move to Numbers v2 happens first; the change of issuer is
then a setting in Litmind and a series prepared in advance, with nothing deployed in Numbers.

See [[issuers-and-series#The day Litmind's invoices become the company's]].

---

## 48. Tax is decided only in Numbers, and Litmind asks

**Decided (owner, 2026-12-30).** No tax rule and no rate stays in Litmind. It sends what was charged
and the customer's facts; Numbers splits. Whenever Litmind needs an answer before an invoice exists
it asks for a **quote**.

This works because Litmind's prices include tax and the amount charged never depends on the
customer's tax situation, so there is nothing for the two to disagree about.

Rules are data per issuer: a company's invoices carry no IRPF withholding (to confirm with Victor).

---

## 49. Every file lives in Cloudflare R2 and is reached only through Numbers

**Decided (owner, 2026-12-30).** Invoice PDFs are stored when issued; expense documents when
entered. One bucket per environment in the EU jurisdiction, no public access, a token limited to the
bucket, encrypted by R2 itself, a hash checked on every read, and a second
copy elsewhere because R2 keeps no versions.

**Revised (owner, 2026-12-30):** no key of ours. Files rely on R2's own encryption.

See [[file-storage]].

---

## 50. Expenses belong to an issuer, with their document, and providers are shared

**Decided (owner, 2026-12-30).** Expenses work as in old Numbers, per issuer, and each keeps its
document: several pages, stored as one PDF.

See [[expenses]].

---

## 51. The scanner fills in only what passes a check, and a person confirms

**Decided (owner, 2026-12-30).** An expense can be read from an upload or the camera by an AI model.
A value is put in the form only when a deterministic check supports it; otherwise the field is left
blank and marked. A provider is matched by tax id only, and an unknown one is flagged with the offer
to create it. Nothing is saved without a person.

See [[expenses#Scanning]].

---

## 52. API users sign their requests, and the API is not on the internet

**Decided 2026-12-30**, on the owner's instruction that the API be very secure. Each application is
an API user with grants and a scope. Its key is an Ed25519 key pair: Numbers stores only the public
half, and every request is signed over its contents with a timestamp and a single-use nonce. The API
has no public address.

**Rejected: a shared secret in a header**, which is what old Numbers has: it travels with every
request, and it sits in the database and in every backup of the system it unlocks.

See [[api-contract#Security]].

---

## 53. The idempotency key is the payment's identity, and it never expires

**Decided 2026-12-30.** The Stripe invoice id for a Stripe sale, the PayPal transaction id, the
refund id for a correction. One choice per kind of payment, never changed. The migration registers
every imported invoice under the key its payment would be sent with, so a notification replayed
after the cutover finds the invoice Litmind issued before it.

**Why the Stripe invoice id and not the charge id**: Stripe's pending API change removes the charge
from the invoice object.

---

## 54. The API's answers are a contract a caller builds its retries on

**Decided 2026-12-30.** Every status means one thing and says what the caller does next: retry the
same request with the same key (`500`, `503`, a timeout), wait (`429`, `202`), or stop and show a
person (`400`, `401`, `403`, `409`, `422`). Something outside the caller's scope answers `404`,
exactly like something that does not exist.

See [[api-contract#Answers]].

---

## 55. The taxable base is what is left of the amount charged

**Decided 2026-12-30.** Litmind rounds base, VAT, withholding and total to four decimals each on
their own, so they need not add up. Numbers takes the total as charged, computes VAT and withholding
as Litmind does, and the base is the remainder. Figures keep four decimals in the personal issuer's
series.

It is one of the deliberate differences from today's invoices, each of them a defect not carried
over. See [[litmind-integration#Deliberate differences from today]].

---

## 56. The interface is a window that works like a desktop application

**Decided (owner, 2026-12-30).** Areas, movable tabs, columns, remembered and named layouts, a
command palette and keyboard shortcuts, as in Litmind's admin, which is the reference for the
experience and not for the code. On Tabler.

Every screen stays an ordinary server-rendered page and a tab shows one in its own frame: the model
Litmind's admin proved, and the one that keeps decision 21's reasons intact.

Full detail in [[interface#A window that works like a desktop application]].

---

## 57. The window is our own open source library, Tabbydock, in its own repository

**Decided (owner, 2026-12-30).** A library called Tabbydock, on the `tin-cat` GitHub account, open source, with its
documentation and runnable examples, written from Litmind's admin shell and generalised. Numbers is
its first user; Litmind's admin moves onto it afterwards, as its own piece of work.

**Rejected: a ready-made docking library.** It covers only the dock, which Litmind's code already
solves, and leaves everything else to write anyway.

**Rejected: building the window inside Numbers**, since every application of the owner's is meant
to use the same one.

See [[interface#Our own library, in its own repository, open source]].

---

## 58. What was decided from the review of 2026-12-30

**Decided (owner, 2026-12-30)**, on [[review-2026-12-30]]. Each is written where it belongs.

- **Files rely on R2's own encryption**; no key of ours (revises 49). See [[file-storage#Where]].
- **Uploaded files are checked for viruses** and converted in the worker, with limits. A separate,
  secret-less workload for the conversion was proposed and judged too much. See
  [[file-storage#How a file is kept honest]].
- **The PDF is made with an open source library.** Restricting the renderer beyond that was judged
  too much.
- **The issuer is part of every address**, never of the session. See
  [[interface#One issuer at a time]].
- **Turnstile only where a stranger can reach** (revises 23).
- **A day with no exchange rate uses the most recent one, and the date of the rate is always shown**
  (revises 16). See [[money#Which rate]].
- **The invoice's date is the moment Numbers issues it.** See [[api-contract#Issuing]].
- **Money is `DECIMAL(18,4)` and an established decimal library** (revises 13).
- **Periods are closed.** See [[expenses#Closed periods]].
- **Tabbydock is built in a session of its own, beside Numbers' core.** See [[implementation-plan]].
- **Everything else the review proposed about leaks, security and construction is accepted**: the
  store of repeated requests keeps no answer; Litmind's request rows drop the customer's data once
  answered; exports are not kept as files; backups have a period and are encrypted to the owner's
  key; development works on a pseudonymised copy; nothing personal in Sentry, jobs or addresses;
  reading one invoice takes the customer's reference; ids that cannot be guessed; TLS and a wider
  signature on the API; a database that says what it is; a database account that cannot delete;
  default deny on the network; the queue on Symfony Messenger; and the rules in [[code-rules]].

---

## 59. What Numbers gains beyond old Numbers

**Decided (owner, 2026-12-30).** A review mode for entering many expenses, a health screen, the
quarter with its closing checklist, expected expenses, categories, a colour per issuer, a digest by
email, balances read from Stripe and PayPal, and a design of its own for the company's invoices,
changeable by uploading a template that is previewed before it is used.

**The gestor is a user**, and **exports are pluggable**: Victor's workbook is the first exporter,
others can be added, and whoever exports chooses. See [[gestor-export#Exporters]].

For Tabbydock: everything by keyboard with proper accessibility, tabs that sleep, and tabs in their
own window that come back. **Rejected for it**: coloured drop zones (it stays visually quiet) and
layouts shown as miniatures.

## 60. The interface is in English and Spanish, and each person chooses (owner, 2026-12-30)

The interface is in English and Spanish. Each person chooses theirs; without a choice the browser's
language is used when it is one of the two, English otherwise. See [[interface#Two languages]].

## 61. An old expense deductible at 0 is imported as fully deductible (owner, 2026-12-31)

Old Numbers took a deductible percentage of 0 for "nothing said": it then used the supplier's
default, and without one deducted the whole expense, which is what was declared. The import keeps
that: the expense's own percentage when above 0, else its supplier's default when above 0, else
100. See [[migration#As built: providers and expenses]].

---

## Open

Everything open, with what it gates, is in [[implementation-plan#Phase 0: decisions and access]].
The questions that belong to the Verifactu stage are in [[verifactu#Open for that stage]].
