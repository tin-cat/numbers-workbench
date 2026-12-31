# The dashboard

The home page once logged in. Panels of current figures, yearly trends, and period-over-period
comparisons. Decided 2026-09-06. What is built is under [[#As built]].

## Who sees it

Those holding `statistics.read`, for the issuers their grant covers. `admin` holds it, like
everything else.

**It shows one issuer at a time**, the one chosen for the window. The owner's own books and the
company's are two taxpayers' accounts, and a figure that adds them describes neither.

A user without it does not see an empty dashboard: they land on the first section they do have
permission for. A page that exists only to say "you cannot see this" is worse than not routing there
at all.

## What it shows

Three bands, coarse to fine.

**Current position.** Invoiced this month, this quarter, this fiscal year. Expenses over the same
periods. Net. The VAT position for the open quarter, which is the number that actually gets paid.

**Yearly trends.** Income and expenses by month across the current year, with the previous year
behind it. Fifteen years of history is available, so a multi-year view is cheap and genuinely
informative.

**Period comparisons.** This month against the same month last year, this quarter against the same
quarter last year. See the warning about partial periods below, which is the thing that makes these
either useful or actively misleading.

Two operational panels earn their place next to the financial ones:

- **Work waiting in the queue**, which is the main operational signal this system produces. It also
  lives in the window's frame. See [[interface#What the window has]].
- **Anything refused**, meaning requests Numbers could not issue and jobs that failed for good. A
  count of zero is the normal state and should be visibly zero rather than absent.

## The quarter

A screen per issuer and quarter (owner, 2026-12-30): VAT charged and VAT deductible and what is owed
between them, withholding, income, expenses and result, each beside the same quarter of the year
before. Under it, **the checklist that closes the quarter**: every expected expense is there
([[expenses#Expected expenses]]), every expense has its document, nothing is waiting in the queue,
the export went out. Closing it is [[expenses#Closed periods]]. The figures are a view of the books
for the owner, not a tax return: the gestor's are the ones that are filed.

## Health

One screen that answers "is everything all right" (owner, 2026-12-30), for whoever holds `admin`:

- each series checked for a gap or a repeat;
- the last backup, how old it is, and when a restore was last drilled;
- files checked against their hashes, and how far behind the second copy is;
- the queue and its oldest job, and what was refused;
- the last exchange rate held and its date;
- keys, certificates and passkeys about to expire;
- whether the database is production's or a rehearsal's, and whether the Turnstile lever is on.

Each line is green or says what is wrong and since when. The same checks feed the alerts.

## The digest

An email to the owner, daily or weekly as they choose: what was issued, refunded and refused, what
is waiting, which expected expenses are missing, and anything on the health screen that is not
green. It names counts and codes, never a customer. It is also how an API key used by someone else
would be noticed. See [[api-contract#Security]].

As built in the first release: the health screen has the series, the documents, the queue, the
stored files, the uploads and their virus check, the keys of applications, the human check and
which installation this is. The digest goes to every active admin who has an email, for as many
days as the schedule says, with what each issuer issued, refunded and cancelled, what applications
were refused by code, and the checks that are not right. Expenses, the exchange rate's fetching,
backups, the second copy, certificates and passkeys are not in either yet.

## Six ways to get this wrong

These are the traps specific to this data, and all are easier to design out now than to notice
later in a chart nobody quite trusts.

**Issuers are never added together.** Every aggregate is of one issuer.

**Corrections must net, not add.** A refund is a negative invoice, and a naive count of invoices
would read it as more activity rather than less. A month with a large refund must show reduced
income, not an inflated invoice count. Every aggregate nets corrections against what they correct.

**Currencies cannot be summed.** There are EUR and USD invoices. Aggregate in **EUR, converting each
invoice at the rate stored on that invoice**, never at today's rate, and say beside a converted
figure which rate and of which date. This is exactly what the
stored-rate decision in [[money#The exchange rate is part of the invoice]] exists to make
possible, and it means a chart drawn in 2030 shows the same figures it showed in 2026.

**Partial periods must compare like with like.** On 6 September, "this month against the same month
last year" comparing six days against thirty is not a comparison, it is a false alarm. Compare the
same day-of-month range and label it as such ("1 to 6 September, against 1 to 6 September 2025").
This matters here more than usual: the business has real seasonality, so a badly framed comparison
looks like a trend.

**Money must not become a float on the way to a chart.** Serialise aggregates as decimal strings,
and format at render. A JSON number becomes a double in the browser,
which is the whole thing [[money]] exists to prevent. It would be a shame for the one place amounts
turn into floats to be the page whose job is showing them.

**Aggregate in SQL.** 58,807 invoices is nothing for the database and a lot for the ORM. No
hydration, no summing in PHP.

## Retention does not break the history

Worth stating because it is reassuring and not obvious: minimization and anonymization strip
**identity**, not amounts. The dates, totals, tax figures and currency all survive every retention
step, so trends and comparisons remain correct and complete across the whole fifteen years.

Only per-customer breakdowns degrade over time, and they degrade to "a customer", never to a gap in
the totals.

## Charts

**Chart.js** (MIT). Tabler's own examples are built around ApexCharts, which Litmind's admin found
is no longer MIT-licensed since its version 5 and replaced with Chart.js. Check both licences again
when the code is written. See [[interface#Assets]].

## As built

The page is "Figures", the first tab of an issuer and where the issuer opens for whoever holds
`statistics.read` covering it; the others open on the first section they do hold.

- **Where it stands**: this month, this quarter and this year so far, invoiced and spent before
  tax and the result, each above the same days of the year before. Then the VAT of the open
  quarter: charged, deductible, owed.
- **The year month by month**: a chart (Chart.js 4, MIT, as is the one package it needs) and
  under it a table of the same figures, with the year before beside it.
- **A page per quarter**: VAT charged, deductible and owed, withheld by customers and from
  providers, invoiced, expenses, result and both counts, beside the year before; then what is
  looked at before closing it: whether it is over, expenses without their document, documents
  still being made, an export made since it ended, and whether it is closed.

How the figures are made: everything in euros, each invoice and expense at the rate it carries;
a refund lowers the month it is made in; a removed expense does not count; the result is invoiced
less expenses, both before tax, with no deductible percentage applied to the expense itself; VAT
owed is VAT charged less the deductible part of the VAT paid.

Not built: the two operational panels (they are on the health screen), "every expected expense is
there" in the checklist (expected expenses do not exist yet), a view of several years, and figures
written the way each language writes them.

## Related

- [[access-control]] for the permission
- [[interface]] for the layout it sits in
- [[money]] for why the numbers must not be floats
