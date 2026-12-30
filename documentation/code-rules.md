# Rules for the code

What must never be written in Numbers v2 (owner, 2026-12-30, from [[review-2026-12-30]]). They go
into the project's `CLAUDE.md` at its first step, **each with the check that enforces it**, because
a rule with no check is forgotten by the third month. They add to the owner's standing rules for
every project; they do not replace them.

- **One way to issue.** The API, the hand-made invoice, the external invoice and the import all end
  in the same issuance. Never a second path that "also" numbers.
- **One handler per thing that can be done.** Controllers, commands and the API call it; none of
  them holds a rule. Nothing is decided in a template or in a Stimulus controller.
- **No name in the code.** No issuer, series, site, provider or API user is ever compared against in
  code. They are data. An architecture test searches for them.
- **The domain imports nothing** from Symfony, Doctrine or a vendor, and names nothing Spanish.
  Enforced by an architecture test (deptrac or similar), not by review.
- **No float.** A static analysis rule refuses `float`, `round()` and `number_format()` outside the
  one module allowed to format for display.
- **No clock but the injected one**, and time zones converted in one place.
- **No check and then insert.** What must be unique is a constraint, and the code handles its
  violation.
- **No retry, no sleep and no swallowed exception** to make something pass. A deadlock or a race is
  understood, then designed out.
- **States are enumerations with named transitions.** No pile of booleans, no "null means not yet".
- **No blob of JSON for anything that is queried.** Lines are rows.
- **No override.** No flag, permission or environment variable that makes a guarantee optional. The
  switches that exist (Turnstile's, the shadow sending) are listed in one place with the step that
  removes them.
- **Temporary code is a module with an end.** The import, the shadow comparison and the imported
  breakdown's lenient constructor live apart, cannot be called from the rest (architecture test),
  and their removal is a step of the plan.
- **Tax rules stay a table and one pure function.** No rule language, no expressions in the
  database. The replay of Phase 4 becomes a permanent test on an invented table of cases.
- **Nothing for a caller that does not exist yet.** No endpoint, option or abstraction for the other
  sites until one of them calls.
- **Ports have fakes, not mocks**, and whatever depends on the database's behaviour (numbering,
  uniqueness, the queue) is tested on a real MariaDB.
- **Tabbydock is never patched from Numbers.** What Numbers needs goes through the documented
  contract or into a release of the library. No vendored, edited copy.

## Related

- [[architecture]]
- [[naming]]
- [[implementation-plan]]
