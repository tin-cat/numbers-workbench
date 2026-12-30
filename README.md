# Numbers workbench

Notes, documentation and decisions for the **Numbers v2** project: the books of every issuer the
owner runs. It issues their invoices, records their expenses, keeps every document, and produces the
workbook each issuer's accounts are presented with.

The code lives in [numbers-2](https://github.com/tin-cat/numbers-2). This repository holds the
thinking behind it. Nothing is built yet.

- **documentation** The design, the plan, the findings in the existing data, the decision log and
  the timeline.
- **infrastructure** Deployment, database, backups, secrets.

## Index

**Building it?** [[documentation/implementation-plan|The implementation plan]] is the sequence, with
what is still to decide and who decides it.

Read in this order:

1. [[documentation/architecture|Architecture]], the shape of the system and why it is that shape.
2. [[documentation/issuers-and-series|Issuers and series]], who issues and under which numbering.
3. [[documentation/api-contract|API contract]], what an application can ask and what every answer
   means.
4. [[documentation/litmind-integration|Litmind's side]], what changes in the Litmind engine.
5. [[documentation/migration|Migration]], what moves, the rehearsal and the cutover.
6. [[documentation/decision-log|Decision log]], every decision taken, with the options rejected.

The rest:

- [[documentation/corrections|Cancellations, refunds and corrections]].
- [[documentation/tax-determination|Tax determination]], the VAT and withholding rules ported from
  Litmind, decided in one place.
- [[documentation/money|Money]], how amounts are represented so they never drift.
- [[documentation/expenses|Expenses]], providers, documents and the scanner.
- [[documentation/file-storage|File storage]], every document in Cloudflare R2.
- [[documentation/gestor-export|The gestor export]], the Excel contract with Victor, one workbook
  per issuer.
- [[documentation/access-control|Users, authentication and permissions]], for people and for
  applications.
- [[documentation/data-retention|Data retention]], who owns the clock and what signals cross.
- [[documentation/compliance-modules|Compliance modules]], how a regulation on invoicing software
  is added later.
- [[documentation/verifactu|Verifactu]], the first such module, for a later stage.
- [[documentation/interface|The web interface]], the framework choices and the layout.
- [[documentation/dashboard|The dashboard]], the statistics home page and the traps in it.
- [[documentation/naming|Naming]], English everywhere, and the boundaries where it is not.
- [[documentation/glossary|Glossary]], our own words and the Spanish regulatory ones.
- [[documentation/source-data-findings|Findings in the existing data]], measured.
- [[documentation/code-rules|Rules for the code]], what must never be written, each with its check.
- [[documentation/review-2026-12-30|The review of December 2026]], what was turned down and the
  ideas still undecided.
- [[documentation/review-2026-09-06|The review of September 2026]], written against the earlier
  design.
- [[documentation/roadmap|Roadmap]], superseded.
- [[documentation/timeline|Timeline]].
- [[infrastructure/deployment|Deployment]], Kubernetes, the database, backups and secrets.

## What this project is, in one paragraph

The owner invoices as a self-employed person and, from now on, through a company, Litmind Labs,
S.L.U. Until now the Litmind engine has issued its own invoices and an older Numbers has kept a copy
of them beside the expenses. Numbers v2 replaces both halves: it is the one system that **issues**
invoices, for either issuer, in whichever series the selling application names, and the applications
keep no invoice data of their own. It decides the tax, stores the documents, records corrections and
owns retention. The first release issues exactly what Litmind issues today. Verifactu, the Spanish
regulation on invoicing software, is added afterwards as a module per issuer, on a core built from
the first day so that it can be.
