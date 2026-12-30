# File storage

Where documents live: invoice PDFs, expense documents, and any other file. Decided 2026-12-30.

## What is stored

| File | Made by | Changes afterwards |
|---|---|---|
| The PDF of an invoice Numbers issued | Numbers, right after issuing, in the customer's language | Never. A correction has its own PDF. Another language is a second file, see below. |
| The document of an invoice a third party issued in our name | The third party; uploaded | Never |
| The document of an expense | Uploaded or photographed, as one PDF. See [[expenses#The document]] | Replaced only by whoever may edit the expense, and the old one is kept until the new one is confirmed |
| The gestor workbooks that were sent | Numbers | Never |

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
| Encryption | R2's own at rest, plus a key of ours sent with each request (SSE-C) | With our key, the Cloudflare account alone does not open the files (owner, 2026-12-30) |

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
- **Served as a download** with a fixed media type and never interpreted by the application's own
  origin, so an uploaded file cannot run as a page.

## Deleting

Only the retention policy deletes a file: an anonymised invoice's PDF names the customer, so it goes
when the record is anonymised. See [[data-retention]]. The bucket lock's age is therefore shorter
than the earliest moment the law lets a file go, and it is set together with the retention periods.

## The second copy

An invoice PDF can be rendered again from the database. **An expense document cannot**: it is the
only copy of a photograph. With no versioning in R2, the second copy is ours to make: a scheduled
job copies new objects to a second bucket with a different provider, and the restore drill in
[[deployment#Backups]] restores files as well as rows.

## Our own key

Every object is encrypted with a key of ours (SSE-C), sent with each request and never stored by
Cloudflare. It protects against someone reaching the bucket through the Cloudflare account. Its cost
is real: **lose the key and every file is unreadable**, so a copy lives outside the cluster, with the
owner, and the restore drill reads a file with it.

## To confirm

- **Where the second copy goes.**

## Related

- [[expenses]]
- [[deployment]]
- [[data-retention]]
