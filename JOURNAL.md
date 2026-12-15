# AI Working Journal

> **DRAFT: edit this before submitting.** The panel scores *how you directed, challenged and overrode the AI*,
> so this log must describe your own decisions. The entries below record what the AI actually produced and
> flagged while the first version of this repo was generated. Add your own prompts, the things you changed,
> and what you disagreed with. Delete anything that is not true for you.

## How AI was used
Claude generated the first full draft of the backend (Spring Boot), frontend (React/TypeScript), tests and docs
from the assessment brief. Everything below needs to be read, run and challenged by me before I stand behind it.

## Log

### 1. Reading the brief, scoping
- **Asked / done:** Extracted the brief; it is deliberately underspecified, so scope had to be chosen.
- **AI proposed:** adjuster-centric scope: caseload, claim detail, status workflow, reserves/exposure, documents,
  repairer messaging, audit trail. Single backend service.
- **My decision:** _(write yours: accept / cut scope / add something)_

### 2. Architecture and data model
- **AI proposed:** one Spring Boot service; H2 file DB; `Claim` aggregate with `ClaimEvent` audit trail;
  optimistic locking via `@Version` exposed to the client; server-defined state machine.
- **Where I should challenge it:** Is H2 acceptable vs PostgreSQL in Docker? Is one service defensible when the
  brief says "separate team builds the backend"? (README explains the reasoning; make sure I can argue the opposite.)
- **My decision:** _…_

### 3. Liability exposure
- **AI proposed:** exposure = reserve − paid on open claims only, **reported per currency** (six markets, no FX).
- **Check:** is excluding APPROVED-but-unpaid vs including it the right call? (Currently included.) Would the
  business want gross reserve as well? _…_

### 4. Async vs sync
- **AI proposed:** only repairer messaging is async (after-commit event + `@Async` listener, `202 Accepted`,
  UI polls while `PENDING`). Everything else synchronous.
- **Known weakness (AI flagged):** in-process async is not durable; a restart loses in-flight deliveries.
  A transactional outbox is the real fix (listed in README gaps). _My view: …_

### 5. Things caught / corrected during generation
- Frontend `tsc` flagged `unknown` error types in the API client test; fixed by casting to `ApiError`.
- A helper trio in `ClaimService` (`load`, `actorName`, `record`) was first package-private; changed to `public`
  because other Spring beans call it through a CGLIB proxy, where package-private calls can misbehave.
- **Limitation, not a catch:** the sandbox that generated this code had no access to Maven Central, so the
  **backend was only syntax-checked, not compiled or tested**. The frontend was type-checked, unit-tested and
  built. I must run `mvn test` myself and fix whatever breaks. _Record what broke here: …_

### 6. Where the AI was probably wrong or weak (to verify)
- Dashboard aggregates in memory; fine for the demo, wrong at scale.
- `ddl-auto: update` instead of migrations.
- No auth: adjuster identity is a header driven by a dropdown.
- Test coverage on the backend is API-level plus a state-machine unit test; there is no service-level unit test
  for the reserve rules beyond the policy-limit case.
- _Add anything else you find._

### 7. Impact on pace and quality
- _Write your own reflection: time saved, what you had to rewrite, what you would not trust AI for next time._

## My own prompts / overrides
| # | What I asked or changed | Why |
|---|---|---|
| 1 | | |
