# Users, authentication and permissions

Who gets in, how, and what each may do. Decided 2026-12-30 on top of 2026-09-06. Nothing
implemented.

## Two doors, two firewalls

Numbers v2 is reached two ways, and they must not share an authentication path:

| | Who | How |
|---|---|---|
| **The web interface** | People | Username and password, then a passkey |
| **The API** | Applications | A signed request from an API user. See [[api-contract#Security]] |

Separate Symfony firewalls, separate credential stores, separate audit trails. An API user's key
must never open the web interface, and a person's session must never authenticate an API call.

Both kinds of user are **many** (owner, 2026-12-30), each with its own permissions and its own
scope. Today there is one of each: the owner, username `lorenzo`, and the Litmind engine.

## How a person signs in

**A strong password, then a passkey. Both, for everyone** (owner, 2026-12-30).

1. Username and password.
2. A passkey: the browser asks the device to prove itself with a fingerprint, a face or its PIN.

A passkey is the strongest second factor there is for a website: it cannot be phished, because the
device answers only to the real address, and there is nothing to intercept or to type. It replaces
the SMS codes this design started with, and with them the dependency on Twilio at every sign-in.

### Passwords

- **Argon2id**, the winner of the Password Hashing Competition and OWASP's first recommendation:
  memory-hard, so specialised hardware buys an attacker far less than against PBKDF2. Parameters
  **m = 19456 KiB, t = 2, p = 1** (owner, 2026-09-06), with `migrate_from` configured so that raising
  them later rehashes each account as its owner signs in. Check OWASP's current figures when the
  code is written. If a host ever lacks argon2: scrypt, then bcrypt, never plain PBKDF2.
- **A policy that follows NIST rather than folklore**: a long minimum, no composition rules, no
  forced rotation, and a refusal of passwords known from breaches. Symfony's
  `NotCompromisedPassword` does the last with a k-anonymity call to Have I Been Pwned when a
  password is set: an outbound request, chosen on purpose.
- **No self-service reset.** With a handful of users, a reset started by an admin, sending a
  short-lived signed link, has less attack surface than a public "forgot password" form.

### Passkeys

- **WebAuthn**, with the device required to verify its user.
- **Several per person.** Enrol at least two (a computer and a phone, or a security key in a
  drawer): one lost device must not be a lockout.
- **A passkey belongs to the address it was made on.** Numbers' web address is therefore chosen
  once: changing it later means every person enrols again. See [[deployment#Addresses]].
- Adding or removing a passkey asks for the password and an existing passkey first.

### Recovery, which is not optional here

There is one admin. If their devices are lost, **nobody can open the system that holds the books**.

- **Recovery codes**, generated at enrolment, shown once, stored hashed like passwords. Each works
  once, in place of the passkey step, and the interface shows how many are left.
- **A break-glass console command** on the server that clears a person's passkeys so they can enrol
  again, and sets a new password when that is what was lost. Shell access is already the highest privilege anyone has, so it adds no attack surface.
  Every use is in the audit log.

### The rest of the sign-in path

- **Cloudflare Turnstile on the forms a stranger can reach**: sign-in and recovery. See
  [[#Turnstile]].
- **Throttling**, per account and per address, on the password step, the passkey step and the
  recovery codes alike. **It delays and never locks**: a stranger guessing at `lorenzo` must not be
  able to keep `lorenzo` out.
- **Session cookies** `secure`, `httponly`, `samesite=lax`, with the session regenerated at sign-in.
- **A session ends** after a time with no use, and in any case after a longest length, both stated
  in the configuration. A person sees their open sessions and can end any of them.
- **A sign-in from a device not seen before sends that person an email.**
- **A token on every form**, checked on the server, and nothing changes on a GET.
- **Nonce-based CSP** with no inline scripts.
- **Asking again** before anything that can expose or replace a secret, let someone in, or lose
  data: a new key for an API user, a change of someone's grants, enabling or disabling a compliance
  module, closing a series. The person confirms with their passkey.

## Turnstile

**Cloudflare Turnstile on the forms a stranger can reach: sign-in and recovery. Not on the forms of
someone already signed in** (owner, 2026-12-30, revising 2026-09-06). Inside a session a token on
every form and a passkey for what matters already do the work, and a challenge there would make
every save depend on Cloudflare.

**Content Security Policy.** Turnstile loads a script and an iframe from
`challenges.cloudflare.com`, so the policy has to allow both explicitly, on those pages. Write it
down before the first deploy.

**Decided (owner, 2026-09-06): fail closed.** If the challenge cannot be verified, the submission is
refused and the person is told why, with the form's contents preserved.

That makes every sign-in depend on Cloudflare. So there is one emergency lever: **an environment
flag that disables Turnstile**, taking effect on a deploy or a restart. Setting it needs shell or
deploy access, which is already the highest privilege. It is off by default, loudly visible in the
interface while on, and every sign-in served while it is set gets an audit entry.

## Permissions

Permissions are **named capabilities**. There is no role hierarchy: with a handful of users it hides
who can do what. The same list serves people and API users.

| Permission | Grants |
|---|---|
| `admin` | Everything, in every issuer, including every permission added later |
| `users.manage` | Add and edit people and API users, their grants, and API users' keys |
| `issuers.read` | See issuers, their identity, their series and their module settings |
| `issuers.write` | Edit an issuer's identity, create, open and close series, establish a series' starting point, enable or disable a compliance module |
| `invoices.read` | See invoices, their corrections and their PDFs |
| `invoices.write` | Issue an invoice, record one a third party issued, cancel, refund or correct one |
| `invoices.quote` | Ask what tax applies. Reveals no invoice |
| `customers.signal` | Tell Numbers a customer cancelled, came back or asked for erasure |
| `expenses.read` | See expenses and their documents |
| `expenses.write` | Add expenses, scan them, and edit or delete the ones one entered oneself |
| `providers.read` | See providers |
| `providers.write` | Add, edit and merge providers |
| `balances.read`, `balances.write` | See and record the financial balances |
| `statistics.read` | The dashboard. See [[dashboard]] |
| `exports.run` | Generate an export of the accounts, download it and send it |
| `periods.close` | Close a period, and reopen one |
| `audit.read` | Read the audit log |

`admin` is special: it is not stored as the full set, it short-circuits the check, so a permission
added in 2028 is held by admins without a data migration. **`lorenzo` holds `admin`.**

A compliance module brings its own permissions when it is built (operating a submission queue, for
instance).

### Grants and scopes

A user does not simply hold permissions: it holds **grants**. A grant is a set of permissions
together with **where they apply**:

- **Issuers**: all of them, or a list.
- **Providers**: all of them, or a list. A grant limited to some providers sees those providers and
  only the expenses that are theirs.
- **Series**, for API users: the list of series the application may name.

A user may hold several grants, which is how "may read both issuers and write in one" is said
without inventing a role: one grant to read, on both; one to write, on one.

**Everything read and everything written is checked against the issuer it belongs to**, in the
domain, not in the screen. Nothing can be fetched without saying whose eyes it is for: every query
takes the scope as an argument, and one test walks every route as a user of one issuer against the
data of another and expects "not found". What lies outside a user's scope answers exactly like something that does
not exist: it is absent from lists, counts and searches, and asking for it by id is a "not found".

`admin` is not scoped.

### What no permission grants

Worth stating, because the instinct to add an override is strong:

- **No permission deletes an invoice.** There is no delete, for anyone. See
  [[decision-log#10. No delete verb, ever]].
- **No permission edits what an invoice was issued with.** Corrections are new records. See
  [[corrections]].
- **No permission changes a number**, moves a series to another issuer, or issues in a series whose
  starting point was not established.
- **No permission reaches around a compliance module**: none suppresses a submission or edits a
  module's record.

The permission system controls **access**, never the guarantees. An "admin can force it" hatch would
become the thing that breaks the books at three in the morning.

### Editing expenses

**Decided (owner, 2026-09-06):** `expenses.write` covers adding expenses and **editing and deleting
the ones the user entered**. Amending someone else's requires `admin`. An expense records who
entered it, and that is what the check reads.

This is unrelated to invoice immutability. An expense is a bookkeeping entry about someone else's
invoice, not a fiscal document we issued.

### Three invariants on `users.manage`

- **Nobody grants what they do not hold**, nor a scope wider than their own. Without this,
  `users.manage` is silently `admin`.
- **The last admin cannot be removed or demoted.** Enforced in the domain, so it holds however the
  change arrives.
- **An API user's key is added as a public key**, by a person who confirms with their passkey. The
  private half is generated where the application runs and never passes through Numbers.

Even with the first guard, treat `users.manage` as near-admin when deciding who gets it.

## The gestor is a user

Victor signs in like anyone else (owner, 2026-12-30), with a grant for the issuers whose accounts
are theirs: `invoices.read`, `expenses.read` and `exports.run`. They choose the export they want and
download it, with the period's documents if they want them. Nothing has to be sent to them by email
for them to have it. See [[gestor-export]].

As built: there is nothing made for the gestor alone. They are a person added on the users screen
and given that grant, and a test holds what it opens (the issuer's invoices, expenses and exports,
and the download) and what it does not (everything else of the issuer and of the installation,
every other issuer, and every change). The period's documents in one file are not built.

## API users

An application that calls the API is an API user: a name, its grants, and its keys. How it
authenticates, why its secret is never stored here, and how its keys are rotated are in
[[api-contract#Security]].

The first one is the Litmind engine: `invoices.quote`, `invoices.read`, `invoices.write` and
`customers.signal`, on the series its sites issue in.

## Bootstrap

The first admin is created by a **console command**, interactively, at deployment. Never a seeded
password in a migration, never a default credential, never a fixture that could reach production.
They enrol their passkeys at their first sign-in.

## What gets audited

An append-only log, readable with `audit.read` and never editable through the application:

- Sign-ins, failed sign-ins, passkey failures, recovery-code use, every break-glass reset.
- Every person and API user created, every grant changed, every key added or retired: who, whom,
  what changed, when.
- Every API call: which API user and key, what was asked, what was answered.
- Every invoice issued, cancelled, refunded or corrected, with the person or the API user behind it.
- Every series created, opened or closed, every starting point established, every compliance module
  enabled or disabled.
- Every workbook generated or sent, with the issuer and the recipient. See
  [[gestor-export#Delivery]].
- Every document downloaded.
- Every period closed or reopened.

The log holds who and what, never a password, a key, a signature or a document's content.

**It cannot be rewritten quietly.** The application's database account may add to it and may not
change or delete a line; each line carries the hash of the one before; and the latest hash is sent
outside the cluster every day. See [[deployment#The database's accounts]].

As built: the log is read on the screen "Audit" (`/audit`), the latest first, a hundred entries at
a time, narrowed by issuer, by the start of an action's name, by who did it, by what it concerns
and by days. Each entry shows when, who (the username or the application's name), the action's
code, the issuer, what it concerns and its details as recorded. Choices taken, each to confirm:

- Who holds `audit.read` for every issuer reads all of it. Who holds it for some issuers reads only
  what was done in those issuers: sign-ins, people, grants and keys belong to no issuer and are not
  shown to them.
- An action is shown by its code (`invoice.issued`), in English in both languages.
- Reading the log leaves no entry in it.

The chain is checked: a command, `app:audit:verify`, to be scheduled daily, reads the whole log
and fails when an entry was changed, removed or added, when the log does not end where its record
says, or when it is not the log the walk before saw (written again from the start, or cut short).
The health screen says a log that does not hold together, and one that nobody has walked for two
days. A break stays on the health screen until somebody deals with it by hand.

Not built: a view that follows the log as it happens, and sending the latest hash outside the
cluster. The command prints the last entry and its hash, which is what would be sent.

## Related

- [[interface]] for how this is presented
- [[api-contract#Security]] for the application side
- [[deployment#Secrets]]
