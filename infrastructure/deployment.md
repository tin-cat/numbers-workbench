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

As built in the first release: the application has `/metrics` (asked with a token of its own,
`METRICS_TOKEN`, at least 32 characters; without one the address does not exist), and four commands
for the cluster to schedule: `app:health:check` (the alert: it fails and logs to Sentry every check
that is not right), `app:files:verify`, `app:uploads:sweep` and `app:digest:send --days=N`. Two more
came with the second phase: `app:files:copy` (the files' second copy, every hour or so; it needs the
second bucket's address and a key that can add and cannot delete, in `FILES_COPY_S3_ENDPOINT`,
`_REGION`, `_BUCKET`, `_KEY` and `_SECRET`) and `app:retention:run` (daily; it connects with the
retention account, `DATABASE_RETENTION_URL`) and `app:audit:verify` (daily; it walks the audit log
and prints its last entry and that entry's hash, which is what is to be kept outside the cluster). Another,
`app:rates:fetch`, keeps the exchange rates: scheduled on working days after 16:15 CET, when the
European Central Bank has published the day's, and once more in the evening in case the first run
failed; it needs to reach `www.ecb.europa.eu` and nothing else. Reading invoices out of their
documents needs a key of the Claude API in the secret `ANTHROPIC_API_KEY`, and the worker must
reach `api.anthropic.com`; without the key the feature is not offered and nothing is sent. Sentry
receives nothing until `SENTRY_DSN` is set. Still to come with the deployment itself: the checks of
certificates (the backups have their check: a night without a full one, or twenty minutes without a shipment of the binary log; the second copy has its own: a file a day without one), and an alert on refusals a caller
cannot fix (they are counted by code and shown, on the screen, in the metrics and in the digest,
but none raises an alert by itself yet).

## As built: what the repository holds for the cluster

Written and proved on the development machine (2026-12-31); nothing of it has been applied
anywhere. It is all in the code repository's `deploy/` and `docker/`, and `deploy/CLAUDE.md` there
says how it holds together.

- **One image for the application**, `ghcr.io/tin-cat/numbers`: the web door, the API door, the
  worker and every scheduled command. It holds no setting and no secret, runs as a user that is not
  root with no capability, and writes nowhere but `/tmp`. Run that way against the development
  database, it serves both doors, runs the worker and the commands, and stops on a missing setting.
- **Two doors as two Deployments** of that image, two replicas each, told apart by one setting. The
  API's Service has no public address and no way in from outside the cluster yet: that is the
  question still open under [[#The two doors]].
- **Probes** on a second port that no Service names: alive (the server) and ready (the application:
  its database answers), so a process that cannot serve replaces none that can.
- **The database**: MariaDB 12.3.4, a StatefulSet that changes only by hand, binary log on, the
  accounts of [[#The database's accounts]] plus one for backups that reads everything and changes
  nothing. Both databases, the rehearsal's and production's, are in it; which one the installation
  runs on is in its secrets.
- **Backups, as [[#Backups]] asks**: a full dump every night and the binary log every five minutes,
  each encrypted with `age` to the owner's public key before it leaves. **The restore to a moment was
  drilled** on the development machine with the last rehearsal's data (58,885 invoices): 2 seconds
  for a full backup, 12 seconds to restore to a chosen moment, the restored invoices, expenses and
  audit trail equal to the source's row for row, a change made after the moment not there, and one
  made after the full backup and before the moment there. `task backup:drill` repeats it. The drill
  with the real bucket and the real key is the first install's last step.
- **The scanner** runs as its own user, not through its image's start-up script, which wants root.
- **Network policies** for everything, refusing by default. Two limits are written in them: the
  cluster did not enforce policies when they were written, and a policy names ports, not services,
  so "the bucket, the mail sender, Sentry and nothing else" cannot be said in one.
- **Secrets by hand**, from a file that never leaves the owner's machine, through commands that are
  printed for the owner to read and that put no value on a command line.
- **Runbooks**: first install, deploy, restore, the rehearsal in production and the cutover,
  secrets, the database.

What the first install still needs decided is listed at the top of `deploy/runbooks/first-install.md`:
the web interface's address, how the site's servers reach the API (and TLS on that way), the four
buckets, the backups' key pair, the mail sender, the human check's keys, the cluster's ingress and
storage classes, and whether its secrets and volumes are encrypted at rest. A backup that did not run is said by the health check: each backup writes when it last ran to a
small database of the server's own (`numbers_watch`), which is in no backup and not in the binary
log. Still to build: for the rehearsal in production, the Job that runs the imports there.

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
