# Data retention

Who owns the clock on invoice data, and what crosses the boundary.

## The principle

**Numbers v2 owns retention for invoices, entirely.** Source applications do not anonymise, minimise
or purge invoice data, and cannot: they hold none. They send signals; Numbers decides and acts.

Two reasons.

**Legal.** The retention clock is a property of the invoice, not of the customer's account. Today in
Litmind a member pressing "delete my account" reaches code that touches fiscal records, which is the
wrong shape: Article 17(3)(b) GDPR exempts processing necessary for a legal obligation, and invoices
are the textbook case. The correct answer to an erasure request is not "erased" but "retained under
legal obligation until date X, then erased". Numbers holding the clock is what makes that answer
expressible.

**Technical**, and load-bearing once a compliance module chains records: a record's hash covers its
contents, so changing a chained record anywhere but in the system that holds the chain destroys the
ability to prove it. See [[verifactu#Why retention lives where the records live]].

Each issuer is the controller of its own customers' data. Retention runs per issuer, and nothing
about one issuer's customers is shown in the other's books.

## The policy already exists and moves across intact

Litmind already separates `anonimizeAllDataExceptInvoicingRelated()` from
`anonimizeInvoicingRelatedData()`, and runs the second only at `COMPLETELY_ANONIMIZED`, whose clock
is the end of the fifth fiscal exercise, on a 30 June, because that is when the IRPF closes. That is
already a fiscal clock rather than a product clock.

What Litmind loses is `anonimizeInvoicingRelatedData()` and the invoice half of
`MigrateUserToCompletelyAnonimizedDataStateService`. The rest of its `UserDataState` machinery stays
exactly as it is, because it is about content and profiles, which Numbers has no business knowing.

**The next batch in Litmind is due on 30 June 2027.** If the cutover has happened by then, Numbers'
retention job runs it. See [[implementation-plan#Phase 8: afterwards]].

## Moving the clock resolves an open question

From `app/config/user-data-state.config.inc.php` in Litmind:

> Attention: This might also apply to invoices from non-cancelled users, we might delete them after
> this same period even if the user hasn't been cancelled. This should be checked with the DPD.

That question exists because Litmind's clock is anchored on the **user**: it counts five exercises
from the cancellation date. So an invoice from 2019 belonging to a still-active member never ages
out, which is almost certainly not what the policy intends.

In Numbers v2 the natural anchor is the **invoice's own exercise of issuance**, because that is the
only thing the fiscal clock cares about. The first release keeps Litmind's behaviour, anchored on
the cancellation it is told about; moving the anchor is a change of policy for the owner and the
data protection adviser, and Numbers is where it can be made.

## Four operations, four different clocks

Keep these separate in the model and in the API.

| Operation | What it does | Floor |
|---|---|---|
| **Minimise** | Drops what the invoice does not need: phone, email, and the **payment processor's customer id**, a stable identifier that resolves to a named person for as long as the processor account exists. Keeps name, tax id, address, amounts, dates, lines, and the references of a single transaction needed for reconciliation. | Earliest clock. Can run while the invoice is fully live |
| **Anonymise** | Strips the customer's identity, from the invoice, from its corrections, and from the history of customer data corrections. **Deletes the stored PDFs**, which name the customer. | Cannot run while any retention period is open: an invoice that does not identify its customer is not a valid invoice |
| **Purge** | Removes the detail. | Never a row: the number and its place in the series stay, and under a compliance module so does the record's skeleton, or every later record becomes unverifiable |
| **Cancel** | Not a retention operation at all. Cancelling an invoice is a correction, a fiscal act that creates a new document. | Keep it out of this family entirely |

The last row matters more than it looks. If one API call ever means both "cancel this invoice" and
"we have finished retaining it", that ambiguity will outlive the project.

After anonymisation an invoice can still be shown and its PDF rendered again, without the customer.

## One record holds the customer

What an invoice knows about its customer is **one record**, not columns spread over tables. Minimise
and anonymise act on that record, and on the history of its corrections. A column that holds
personal data is registered with retention, and a test fails when one is not: forgetting a column
is the way this kind of job goes wrong.

Three places that are easy to miss are designed not to hold a customer at all: the store of repeated
requests keeps the invoice's id and not its answer ([[api-contract#Idempotency]]), a queued job
carries ids ([[architecture#Nothing slow in a request]]), and a sent export is recorded by its hash
([[file-storage#What is stored]]).

## Computing the clock

Numbers takes the **maximum** of the applicable periods (tax prescription, the commercial books
requirement, and any compliance module's own conservation duty), computed from the close of the
exercise rather than from the invoice's date. Sources never see the arithmetic.

The periods are put in front of Victor once. The architecture does not change either way; only a
setting does. The file store's lock is set together with them. See [[file-storage#Deleting]].

## The signals that flow inward

Three messages, sent by Litmind through the API with `customers.signal`:

- **customer cancelled on date X**
- **customer came back** (a cancelled member can return)
- **erasure requested on date X**

All are **recorded, not obeyed on arrival**. Numbers applies the fiscal clock and acts at the
earliest lawful moment.

Litmind's infringing level, which drives its 180 day, 2 year and 5 year fork, only moves the
*partial* anonymisation, and invoicing data is touched at complete anonymisation. So Numbers never
needs to know it exists.

`Users\Events\MigratedToUserDataState` is already published on every transition in Litmind, so the
carrier exists. It needs a subscriber that forwards the cancellation transitions.

## What a reader is told

Because sources hold no copy, a source asking for an invoice is told what state it is in: live,
minimised, anonymised or purged, with the relevant date. The account page can then say honestly
"invoice WEB/24/01234, 12.10 EUR, details retained for tax purposes until 30/6/2031" rather than
either lying or answering "not found".

## Backups

A backup holds what has since been erased. Rolling backups are kept for a fixed period and no longer;
the backups taken at the cutover are sealed with a date ([[migration#What is kept of the cutover]]).
The period is set together with the others.

## Expenses

An expense's document names a provider, who is sometimes a person. Expenses and their documents are
kept for the same fiscal periods and deleted by the same job. Nothing else about them is decided
yet.

## As built

The job exists and runs on the development machine. It is `app:retention:run`, meant for a daily
schedule, under a database account of its own that can change nothing else.

**What is decided by the owner and built as decided**

- Numbers holds the clock; applications send the three signals, which are recorded and not obeyed.
- The clock is Litmind's, anchored on the cancellation it is told about: a number of years after
  the customer left, then to the end of that year, then to the day of the following year on which
  that year is closed. With five years and the 30th of June, somebody who left on 20/7/2025 stops
  being named on 30/6/2031.
- Minimising drops email, phone and the processor's customer id. Anonymising drops name, tax id and
  address as well, from every version of the customer's data, and removes the stored PDFs; the
  document can be asked for again and comes out without the customer.
- Every column that holds something of a customer says when it goes, and a test fails for one
  that does not.

**What is a setting, per issuer, with nothing set**

Each issuer has its own policy, set on its settings page by whoever may change the issuer, with a
fresh proof: the years, the day its year is closed, and optionally the days after which contact
details go. **An issuer with no policy keeps everything**, so nothing is erased until somebody says
how long. The two issuers close their year on different days (income tax on the 30th of June, the
company's tax on the 25th of July), which is why the day is the issuer's and not the installation's.

**Defaults taken while building, each the owner's or the adviser's to confirm**

- *A customer who came back is kept*, and so is one who comes back on the very day they left. Asking
  for erasure counts as leaving on that day, with the same clock: nothing goes sooner for having
  asked, since the obligation to keep is the same.
- *An invoice issued after its customer left* (a late charge, an import) counts from its own day.
- *Contact details go a number of days after leaving*, if the issuer sets a number, and otherwise
  stay until the name goes. The design said only "earliest clock"; no number is proposed here.
- *What stays on an anonymised invoice*: country and province (what its tax was decided by), the
  application's own reference for the customer (an id that means nothing once the application has
  anonymised its side), and the processor's ids of that one payment and refund. The processor's
  customer id goes at minimising, as decided.
- *An invoice made by hand in the interface* has no application behind it, so nobody ever says its
  customer left and it is kept for good. This is the open question the note above quotes from
  Litmind's configuration, and anchoring on the invoice's own year would close it.
- *Periods are not the maximum of several computed by Numbers*: the issuer's policy is one number
  of years and one closing day, to be set from what the accountancy says.

**Not built**: purging; the date in what a reader is told (the state is told); anything for
expenses and their documents; backups.

## Related

- [[architecture]]
- [[api-contract]]
- [[file-storage]]
- [[litmind-integration]]
- [[verifactu]]
