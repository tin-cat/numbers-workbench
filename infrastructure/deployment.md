# Deployment and infrastructure

## Stack

PHP / Symfony, DDD and hexagonal architecture, with MariaDB, deployed to Kubernetes.

Hexagonal is a genuine fit here rather than a habit: the file store, the PDF renderer, the document
reader, the exchange-rate source and the compliance modules are all real ports, each with an obvious
test double.

Two traps to watch for, both cases where architectural purity would fight the domain:

- **The series aggregate.** Its invariant spans every number it has given out, and the usual advice
  to keep aggregates small is not available. See [[architecture#One writer per issuer]].
- **Retention as eventual consistency.** It is a deterministic scheduled job with a legal clock, not
  a saga. See [[data-retention]].

## Where it runs

**The cluster the owner's other projects run on, `woody-k8s`, in its own namespace, `numbers`**
(owner, 2026-12-30). The cluster is shared: this project's reach is that namespace and nothing else.

Kubernetes is here for its **deployment process and portability**, not for scale. At fifteen
invoices a day there is no scaling problem to solve. Rolling deploys, health checks, declarative
configuration and the ability to stand the whole thing up elsewhere from a manifest are the reasons.

**Every action on production is the owner's hand.** This project has no exception to that rule. The
work produces images, manifests, runbooks and exact commands; the owner runs them.

### Workloads

| Workload | Replicas | What it does |
|---|---|---|
| Web | 2 | The web interface and the API. Two for rolling deploys with no downtime, not for throughput |
| Worker | 1, restarted by the cluster | Consumes the queue: PDFs, scans, file conversions, email, file copies. Jobs are claimed with a lock in the database, so a second worker is safe when wanted |
| Virus scanner | 1 | An open source scanner the worker hands every uploaded file to. It holds no secret. See [[file-storage#How a file is kept honest]] |
| Scheduled jobs | CronJobs | Exchange rates, retention, the sweeper that ends anything left open, backups and their checks |
| Database | 1, on a persistent volume | MariaDB, Numbers' own. See [[#The database is Numbers' own]] |

Images are built and pushed to `ghcr.io/tin-cat` on request. Pushing an image deploys nothing.

Several replicas are safe without any coordination between them because the database orders the
issuances. **Do not autoscale the issuance path.**

### The two doors

| Door | Reachable from | How |
|---|---|---|
| **Web interface** | The internet, **only through Cloudflare** | The cluster's public entry, TLS, accepting only requests Cloudflare authenticates, so it cannot be reached around it. Turnstile on sign-in and recovery |
| **API** | Only the hosts of the applications allowed to call it, over the private network | A service with no public address, spoken over TLS, plus a network policy naming who may connect |

Litmind's web servers are machines on the same private network as the cluster, so the API never
leaves it. **To settle with the owner when the manifests are written**: the exact way a machine
outside the cluster reaches a service inside it on that network.

### Addresses

The web interface's address is **chosen once**: passkeys belong to the address they were made on, so
changing it later means every person enrols again. See [[access-control#Passkeys]]. Old Numbers
answers at `numbers.tin.cat` today; whether v2 takes that name at cutover or a new one from the
start is the owner's choice, made before the first passkey is enrolled.

### What Numbers may call

Everything is refused by default, in and out of the namespace. Numbers may connect to the bucket and
its second copy, the document reader, the mail sender, the breach check for passwords, Sentry, the
exchange-rate source, Turnstile and the payment processors whose balances it reads, and to nothing
else.

### Images and dependencies

Lock files for every dependency, an audit of known vulnerabilities inside the one command that runs
every check, images named by digest, and containers that do not run as root, on a file system they
cannot write.

### Schema changes

Two web replicas are replaced one at a time, so old code and new code run together for a moment.
**Every schema change adds first and removes in a later release**: a column the old code does not
know about, never one it needs taken away.

## The database is Numbers' own

**MariaDB, Numbers' own server, running in Numbers' own Kubernetes deployment** (owner,
2026-12-30).

Numbers is a service entirely separate from Litmind. They share no database and nothing else: that
both run on the same physical server today, Litmind in one virtual machine and the cluster in
another, is a coincidence of hosting and nothing may depend on it. Numbers must be able to run on
another server or another cluster with no change but its addresses.

What follows from running the database in the cluster:

- **One instance, on a persistent volume**, as a StatefulSet in the `numbers` namespace, reachable
  only from Numbers' own workloads by network policy. No replication: at this volume it would be
  machinery without a purpose.
- **The volume is not the safety of the data. The backups are.** See [[#Backups]]: point-in-time
  recovery, kept outside the cluster.
- **Moving to another cluster is a restore**, rehearsed by the restore drill, plus a redeploy. That
  is the price of keeping everything of Numbers in one deployment, and at this size (the whole
  dataset fits in memory, a full dump is megabytes) it is minutes.
- **An upgrade of MariaDB is a planned step with a backup before it**, never a side effect of a
  redeploy: the image version is pinned.

### The database's accounts

"No delete" and "append-only" are not left to the application alone:

| Account | May |
|---|---|
| The application's | Read and write, **with no DELETE on invoices, their lines, their corrections or the audit log, and no UPDATE on the audit log** |
| The retention job's | What minimising and anonymising need, and nothing else |
| The migrations' | Change the schema. Used by the deploy step only |

**Every database says what it is**: production's, or a rehearsal's. Numbers shows it in the window's
frame and refuses a request marked for the other kind. See [[migration#Rehearsal in production]].

The volume is encrypted at rest.

## Durability

The threat is the partial write, not disk failure. Everything commits in one transaction, with an
outbox for what follows. See [[architecture#Everything commits together]].

### Backups

In order of what actually matters:

1. **Point-in-time recovery**, not only nightly dumps: full backups plus the binary log, shipped
   continuously. A day lost is a day of invoices whose numbers customers already hold.
2. **Somewhere a mistake cannot reach.** Database backups and the files' second copy live outside
   the cluster and outside the main bucket, under credentials the application does not hold.
   **Backups are encrypted to a public key before they leave**; the private half is the owner's, so
   the cluster can write a backup and cannot read one.
3. **For a stated time.** A backup holds what retention has since erased, so rolling backups are
   kept for a fixed period, set with the retention periods, and no longer. See
   [[data-retention#Backups]].
4. **Files as well as rows.** R2 has no versioning: an invoice PDF can be rendered again, a
   photographed expense cannot. See [[file-storage#The second copy]].
5. **Restore drills, performed and timed.** A backup that has never been restored is a hypothesis. A
   drill restores the database to a moment, restores the files, and opens an invoice and an expense
   document.

At this data size a full dump is megabytes, so drills can genuinely run on a schedule.

## Secrets

Kept in the cluster's secret store, never in an image, a repository, a log, a command line or an
error message.

| Secret | What its loss means |
|---|---|
| The database credentials | The books |
| The R2 token | The documents |
| The application secret that signs sessions and links | Sessions can be forged |
| The AI provider's key | Cost, and whatever is sent for reading |
| The mail and Turnstile credentials | |
| An issuer's certificate, once a compliance module needs one | Someone can sign as that issuer. Per issuer, with its expiry in a calendar and a copy outside the cluster. See [[verifactu]] |

A plain Kubernetes Secret is base64 in etcd, which is not encryption: use sealed or external
secrets, or at minimum confirm etcd is encrypted at rest.

**No API user's secret is among them.** Numbers holds only public keys. See
[[api-contract#Security]].

## Watching it

- **Sentry**, the owner's organisation on sentry.io, as its own project. It is sent no personal
  data: none by default, no request body, and a scrubber with a test of its own for names, tax ids
  and emails in a message.
- **Metrics** for the cluster's existing Prometheus: the queue's depth and its oldest job, refusals
  by code, failed deliveries, files that failed their hash check.
- **Alerts that a person sees**: a job older than an hour, any refusal a caller cannot fix by
  itself, a file that does not match its hash, a backup that did not run.

## What is deliberately not needed

Worth recording, so nobody adds it later out of habit. At fifteen invoices a day, with a peak of
eleven in one minute across fifteen years:

- No sharding, no partitioning, no read replicas.
- No event sourcing, no CQRS read model.
- No message broker. The queue is a table and a worker.
- No leader election or pod affinity. The database lock is the serialisation.
- No autoscaling on the issuance path.

## Related

- [[architecture]]
- [[file-storage]]
- [[access-control]]
- [[implementation-plan]]
