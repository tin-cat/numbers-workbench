# Issuers and series

Who issues, and under which numbering. Decided 2026-12-30.

## Issuers

An **issuer** is a taxpayer whose books Numbers v2 keeps: it issues invoices in its own name and
bears its own expenses. There are two.

| Issuer | Tax id | Kind | State |
|---|---|---|---|
| Lorenzo Herrera Aznar | `39898734J` | Self-employed person (autónomo) | Issuer of every invoice so far |
| Litmind Labs, S.L.U. | `B32631400` | Company (sociedad limitada unipersonal) | Founded, issues nothing yet |

Litmind Labs' address is Plaça Universitat, 3, 6th floor, 08007 Barcelona. Invoices print it as the
deed words it.

### What belongs to an issuer

Everything fiscal: its series, its invoices, its expenses, its financial balances, its workbook for
the gestor, its figures on the dashboard, its compliance modules and, when one needs it, its
certificate. Nothing fiscal is ever summed or listed across issuers unless a screen says so
explicitly.

What is shared: the people who sign in and the API users (each limited to the issuers it is granted,
see [[access-control]]), and the **providers** directory, because DHL is the same company whoever it
invoices. A provider's defaults that differ by issuer, such as the deductible percentage, are held
per issuer. See [[expenses]].

### An issuer's identity changes, and invoices remember

An issuer's legal name, the tax id as it is printed, and its address are an **identity version**
with a date from which it holds. Changing the address creates a new version; it never edits the old
one. Every invoice stores the version it was issued with, so a 2015 invoice shows the 2015 address
for ever.

This is not hypothetical: the history already carries ten identities of one issuer, one of them a
misprint on 6,343 invoices. See [[source-data-findings#The issuer has had ten identities]]. They are
imported as printed.

### Tax rules belong to the issuer too

The rules in [[tax-determination]] were written for a self-employed person. **A company's invoices
carry no IRPF withholding**, so the customer's election to have it applied means nothing once the
company issues. Each issuer therefore has its own rule set, and Litmind learns whether the election
is available from the quote, never from its own code. **CONFIRM with Victor** before the company
issues its first invoice.

### The invoice's design belongs to the issuer too

- **Lorenzo Herrera Aznar's invoices keep today's design**, exactly: it is the document Litmind
  produces now, and it must not change.
- **Litmind Labs gets a design of its own** (owner, 2026-12-30). Its first invoice has no past to
  match.
- **A design can be changed by uploading a template** (owner, 2026-12-30). The upload shows **a
  preview of real-looking invoices with it** (a short one, one that runs to a second page, a
  correction, one in each language) so that whoever made the template sees whether it is right
  before it is used. Each accepted template is a new version with a date from which it applies; an
  old version is never edited, because an invoice is always rendered with the version it was issued
  with. See [[file-storage#What is stored]].

**To settle when it is built** what the template is. Two candidates: **a PDF used as the paper**
(the letterhead, the footer, the page for what continues), over which Numbers sets the invoice's
contents with a few settings for margins, typeface and colour; or **a word processor file with named
fields**, which gives full freedom over the layout and needs a converter to PDF in the image. The
first is simpler and exact; the second is what someone used to a word processor expects. After the
cutover.

An issuer also has **a colour**, which the window's frame carries. See
[[interface#One issuer at a time]].

## Series

A **series** is one numbering sequence. It belongs to exactly one issuer and never moves to another.

| Property | Meaning |
|---|---|
| Issuer | Whose invoices these are. Choosing a series chooses the issuer. |
| Code | Its name within the issuer: `WEB`, `WEBANULACION`. |
| Format | How a number becomes a code: `WEB/{yy}/{number, 5 digits}`. The year is the year of issue in Europe/Madrid. |
| Counter | Continuous for ever (`WEB` is in the fifty-six thousands and does not restart in January), or restarting each year (the hand-made `21001`, `22007`). |
| Numbering | **By Numbers**, which assigns the next number, or **external**, where a third party numbered the document. See [[#Invoices somebody else issues in our name]]. |
| Kind | Ordinary, or corrective. An ordinary series names the corrective series its corrections go to. |
| State | Open or closed. A closed series issues nothing new and loses nothing. |
| Starting point | The number the next invoice continues from. See below. |

### The rules

- **The caller names the series, Numbers assigns the number** (owner, 2026-12-30). Litmind knows
  which of its sites sold what, so it says which series the invoice belongs to. It never proposes a
  number, and nothing in the API lets it.
- **A caller may only name a series it has been granted.** An API user is given a list of series;
  any other series answers exactly like one that does not exist. See [[api-contract#Security]].
- **A correction's series is not chosen.** It is the corrective series of the invoice being
  corrected. This is what sends the refund of an old sale to the issuer of that sale, whatever the
  caller's current series is.
- **The number is assigned as late as possible** in the transaction, after every check has passed,
  under a locking read of the series row. A request that fails validation burns no number.
- **Unique by construction**: a unique constraint on `(series, number)` and one on
  `(issuer, code)`.
- **A series refuses to issue until its starting point has been established by a person**: the last
  number used, for a series that continues an old one, or "starts at 1" for a new one. A wrong
  starting point is the one unrecoverable error in the migration, so there is no default. See
  [[migration#The one value that must be exactly right]].
- **Closing is not deleting.** A series is closed when nothing more should be issued in it, and its
  invoices stay.

Corrective invoices and invoices issued by a third party each need their own series by law (article
6.1.a of the invoicing regulation, RD 1619/2012, which also asks for one series per third party), so
the two rules above about corrective and external series are the regulation's, not a preference.
Read the consolidated text before relying on the wording.

## Series inventory

### Lorenzo Herrera Aznar

| Series | Numbering | Format | Who issues in it |
|---|---|---|---|
| `WEB` | By Numbers, continuous | `WEB/{yy}/{number, 5 digits}` | The Litmind engine, through the API. Continues from the last number Litmind used. |
| `WEBANULACION` | By Numbers, continuous | `WEBANULACION/{yy}/{number, 5 digits}` | Corrections of `WEB`. |
| Hand-made | By Numbers, restarts each year | `{yy}{number, 3 digits}` | Invoices made by hand in Numbers: consultancy, Tin.cat jobs, the monthly invoice to Litmind Labs. Continues the 78 that exist. |
| Hand-made, corrective | By Numbers | To choose | Corrections of the hand-made series. Created with it. |

`WEB` is shared today by three sites of the Litmind engine (litmind, photolancers, starring), one
sequence. That stays as it is until the owner gives a site its own series, which is a new series and
a change of the code that site names: nothing else.

### Litmind Labs, S.L.U.

None exists yet. Each is created when it is first needed, and its name and first number are the
owner's choice at that moment.

| Series | Numbering | Who issues in it |
|---|---|---|
| Litmind sales | By Numbers | The Litmind engine, from the changeover. |
| Litmind sales, corrective | By Numbers | Corrections of the above. |
| Apple | External | Invoices Apple issues in the company's name. |
| Google | External | Invoices Google issues in the company's name. |
| Hand-made, and its corrective | By Numbers | Invoices made by hand in Numbers. |

How Apple and Google are invoiced is not known yet (owner, 2026-12-30). The structure for them is
here; nothing more is built until it is.

## Invoices somebody else issues in our name

Apple and Google send, each period, an invoice they made "as if we had made it". It is an invoice of
the issuer, it belongs in the books and in the workbook, and Numbers did not number it.

Such an invoice goes in an **externally numbered series**, one per third party:

- The number is the one printed on the document. Numbers records it, refuses a repeat, and never
  allocates in that series.
- The third party's own PDF is the document, stored like any other. Numbers renders nothing.
- A gap in their numbering is reported, not refused: the sequence is theirs.
- It is entered by hand, by someone holding `invoices.write` for that issuer. The reader that
  pre-fills expenses from a scan ([[expenses#Scanning]]) can later pre-fill these as well.

## Invoices between the two issuers

The owner will invoice the company every month as a self-employed person. That one document is an
invoice of one issuer and an expense of the other.

When a hand-made invoice's customer is another issuer in Numbers (its tax id matches), Numbers
offers to record the matching expense for that issuer in the same step, with the PDF it has just
rendered attached. It is offered, never automatic: the two sets of books stay independent, and each
entry is one a person confirmed.

## The day Litmind's invoices become the company's

Until the owner says so, Litmind's invoices are Lorenzo Herrera Aznar's, in `WEB`, exactly as today.
The change is prepared in advance and happens in one step:

1. In Numbers: create the company's series for Litmind's sales and its corrective series, establish
   their starting numbers, and grant both to Litmind's API user. Nothing changes yet.
2. On the day, in Litmind: the series its sites name changes, together with Litmind's own legal
   texts. From that request on, every new invoice is the company's, in the new numbering.
3. A sale charged before the change and invoiced after it still carries `WEB`, because Litmind names
   the series when the sale happens, not when the invoice is delivered. `WEB` is closed once those
   have drained.
4. `WEBANULACION` stays open for as long as an old sale can be refunded. A refund of an old sale is
   Lorenzo Herrera Aznar's correction (owner, 2026-12-30), and it gets there by itself, see
   [[#The rules]].

Nothing in Numbers is deployed for the change. What else changes that day, outside Numbers, is in
the Litmind workbench: `legal/Litmind Labs SLU/change-of-holder-checklist.md`.

## Related

- [[architecture]]
- [[api-contract]]
- [[corrections]]
- [[compliance-modules]]
