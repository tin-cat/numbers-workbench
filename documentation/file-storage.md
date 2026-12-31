# File storage

Where documents live: invoice PDFs, expense documents, and any other file. Decided 2026-12-30.

## What is stored

| File | Made by | Changes afterwards |
|---|---|---|
| The PDF of an invoice Numbers issued | Numbers, right after issuing, in the customer's language | Never. A correction has its own PDF. Another language is a second file, see below. |
| The document of an invoice a third party issued in our name | The third party; uploaded | Never |
| The document of an expense | Uploaded or photographed, as one PDF. See [[expenses#The document]] | Replaced only by whoever may edit the expense, and the old one is kept until the new one is confirmed |

A workbook that was sent is **not** kept as a file: it lists every customer the issuer ever had,
and a stored copy would keep those who are later anonymised. What is kept is that it was sent: its
hash, its date, who asked for it and who received it. See [[gestor-export#Delivery]].

**The PDF is stored, not rendered on request** (owner, 2026-12-30). The file a customer downloads in
2031 is the bytes produced in 2026, whatever the template has become since.

Litmind renders an invoice in whatever language the reader uses at that moment. To keep that, an
invoice asked for in a language it has no file in is rendered once in that language, with the
template version it was issued with, and that file is stored too.

Invoices migrated from Litmind have no stored PDF, because Litmind never stored one. Each gets its
file the first time it is asked for, rendered with the template Litmind uses today, and stored from
then on. See [[migration]].

## Where

**Cloudflare R2**, through its S3-compatible API (owner, 2026-12-30), behind one port: the rest of
the code asks a `FileStore` to put, get and delete, and knows nothing of R2. On the development
machine the adapter points at a local S3-compatible server, so development never holds a production
key.

| Setting | Value | Why |
|---|---|---|
| Buckets | One per environment, used by nothing else | A leaked development key opens nothing real |
| Jurisdiction | `eu`, chosen when the bucket is created | It guarantees where the objects are, and it cannot be changed afterwards |
| Public access | None. No public bucket address, no custom domain | Nothing is ever fetched from R2 by a browser |
| Token | Object read and write on that one bucket, nothing else | R2 tokens can be limited to named buckets |
| Bucket lock | On the invoice and expense prefixes, by age | An object under a lock cannot be overwritten or deleted, even by a holder of the token |
| Encryption | R2's own, at rest and in transit. No key of ours | Decided (owner, 2026-12-30): we do not encrypt files ourselves. A key of ours would be one more thing whose loss loses every file, and with the bucket's lock it could never be changed |
| Scans | Their own prefix, outside the lock | A document uploaded for reading and never saved as an expense is deleted by a sweeper after a few days |

Checked against Cloudflare's documentation on 2026-12-30: R2 has **no object versioning** and does
not implement S3 Object Lock; **bucket locks** are its own mechanism and are what protects against
deletion. Check again when the bucket is created.

## How a file is kept honest

- **Every file has a row**: what it is, whose it is, its key, size, media type and SHA-256, who
  stored it and when. A file with no row does not exist for the application, and a row is written in
  the same transaction as the record it belongs to.
- **Every read checks the size and the hash** against the row before a byte is served. A file that
  does not match is an alert, not a download.
- **Keys are write-once.** A key carries the issuer, the kind, the record's id and the content's
  hash, and never a name or a tax id. New content is a new key.
- **Downloads go through Numbers.** A person or an API user asks Numbers, Numbers checks the
  permission and the scope, and streams the file. No address into the bucket is ever handed out.
- **Uploads are limited before they are read**: type by content, not by extension; size and page
  count against fixed limits. See [[expenses#Limits]].
- **Every uploaded file is checked for viruses** right after it arrives (owner, 2026-12-30), by an
  open source scanner running beside the worker. Until it has passed, the file cannot be opened or
  downloaded; one that fails is kept apart, reported, and never served.
- **Files are converted in the worker, never in a request**, with a limit on time and on memory, by
  maintained open source libraries kept up to date. Uploads come only from people who are signed in.
- **Served as a download** with a fixed media type and never interpreted by the application's own
  origin, so an uploaded file cannot run as a page.

## Deleting

Only the retention policy deletes a file: an anonymised invoice's PDF names the customer, so it goes
when the record is anonymised. See [[data-retention]]. The bucket lock's age is therefore shorter
than the earliest moment the law lets a file go, and it is set together with the retention periods.

As built: the file's row is marked in the transaction that anonymises the invoice, and from then on
nothing reads it; its bytes leave the bucket at the end of the same run, or of the next one if the
bucket refuses. The row stays, with the mark. A file marked for over a day is on the health screen.

## The second copy

An invoice PDF can be rendered again from the database. **An expense document cannot**: it is the
only copy of a photograph. With no versioning in R2, the second copy is ours to make: a scheduled
job copies new objects to a second bucket with a different provider, under credentials that can
add and cannot delete, and the restore drill in
[[deployment#Backups]] restores files as well as rows.

As built: the command `app:files:copy`, to be scheduled, sends a hundred files a run, the oldest
first, and records each in `file_copies`. It copies expense documents and logos, not invoice PDFs.
Each file is read and compared with its recorded size and hash before it is sent, so a damaged file
is never copied over nothing: it is reported instead. A file still without its copy a day after it
was stored shows on the health screen and raises the alert. A file removed by retention is not
removed from the second bucket by the application, which cannot delete there: the second bucket
needs a rule of its own for how long it keeps things (to decide with the retention periods).
Bringing a file back from the second bucket is done by hand; no screen does it.

## To confirm

- **Where the second copy goes.**
- **Whether invoice PDFs are copied too.** Today they are not, since they can be drawn again.
- **How long the second bucket keeps a file that retention removed from the first.**

## Related

- [[expenses]]
- [[deployment]]
- [[data-retention]]
