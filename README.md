# ProtectYou Claims Workbench

A full-stack workbench for claims adjusters: manage a caseload, review a claim, move it through its
lifecycle, track outstanding liability, attach documents and message the partner repairer.

| Layer    | Choice                                                    |
|----------|-----------------------------------------------------------|
| Backend  | Java 17, Spring Boot 3.3, Spring Data JPA, Bean Validation |
| Database | H2 (file mode, `backend/data/`) with seed data            |
| Frontend | React 18 + TypeScript, Vite, React Query, React Router    |

## Run locally

Prerequisites: JDK 17+, Maven 3.9+, Node 18+.

```bash
# 1. Backend  -> http://localhost:8080  (seeds 30 demo claims on first start)
cd backend
mvn spring-boot:run

# 2. Frontend -> http://localhost:5173  (proxies /api to :8080)
cd frontend
npm install
npm run dev
```

Tests: `cd backend && mvn test` · `cd frontend && npm test`.
To reset all data: stop the backend and delete `backend/data/`.

In the UI, pick an adjuster in the top-right ("Signed in as"). That selects your caseload and is sent as an
`X-Adjuster-Id` header so the audit trail records who did what. It stands in for real authentication.

## What an adjuster can do

- **Caseload** with filters (status, type, priority, search), sorting (including oldest-first for ageing), paging,
  SLA-breach flags and a summary bar with **outstanding liability per currency**.
- **Claim detail**: loss details, claimant, policy, financials, activity timeline.
- **Status changes** limited to valid next steps (the buttons come from the server's `allowedTransitions`).
- **Reserve / paid updates** with policy-limit checks.
- **Documents**: upload (pdf/png/jpg/txt, 10 MB) and download.
- **Repairer messages** sent asynchronously with live delivery status.
- **Register a new claim** (first notice of loss) with policy-period validation.

## Domain model

`Claim` is the aggregate. It references `Claimant` (policyholder), `Policy`, an assigned `Adjuster` and an optional
partner `Repairer`, and owns `ClaimEvent` (append-only audit trail), `ClaimDocument` and `ClaimMessage`.

Lifecycle (enforced in `ClaimStatus`):

```
NEW → UNDER_REVIEW ⇄ INVESTIGATION → APPROVED → SETTLED → CLOSED
  └────────────┴──────────────┴→ REJECTED → (UNDER_REVIEW | CLOSED)
```

Business rules: reject needs a reason; approve needs reserve > 0; settle needs a payment recorded; reserve ≤ policy
limit and paid ≤ reserve; loss date must be inside the policy period.

**Liability exposure** = `reserve − paid`, counted only for open claims (NEW, UNDER_REVIEW, INVESTIGATION, APPROVED).
Reported per currency because the six markets use different currencies and summing without FX would be wrong.

## API contract (summary)

The backend owns the contract; the frontend mirrors it in `src/api/types.ts`. Errors are always RFC 7807
problem details (`title`, `detail`, optional `errors` map).

| Method & path | Purpose |
|---|---|
| `GET /api/claims?status&type&priority&adjusterId&q&page&size&sort` | Paged, filtered caseload |
| `GET /api/claims/{id}` | Detail incl. `allowedTransitions` |
| `POST /api/claims` | Register a claim |
| `POST /api/claims/{id}/status` | `{status, note, version}` |
| `PUT /api/claims/{id}/reserves` | `{reserveAmount, paidAmount, version}` |
| `GET /api/claims/{id}/events` | Timeline |
| `GET/POST /api/claims/{id}/documents`, `GET …/{docId}/content` | Documents (multipart upload) |
| `GET/POST /api/claims/{id}/messages` | Repairer thread; POST returns `202 Accepted` |
| `GET /api/dashboard/summary?adjusterId` | Counts, SLA breaches, exposure per currency |
| `GET /api/adjusters`, `/repairers`, `/policies` | Lookups |

| Code | Meaning |
|---|---|
| 400 | Validation failed (field errors in `errors`) |
| 404 | Not found |
| 409 | Stale `version`: someone else changed the claim |
| 413 / 422 | File too large / business rule violated |

## Key design decisions

| Decision | Why | Alternative considered |
|---|---|---|
| **One Spring Boot service** (modular packages) | The domain is one cohesive aggregate; a second service would add network failure modes and distributed-transaction problems with nothing gained at this scale. Package boundaries (`domain/repo/service/web`) make a later split straightforward (documents and messaging are the first candidates). | Microservices per capability |
| **H2 file DB + JPA** | Zero-setup for reviewers, relational model fits claims data, `ddl-auto: update`. Switching to PostgreSQL is a driver + URL change. | PostgreSQL via Docker Compose (heavier to run); Mongo (weak fit for transactional status/financial invariants) |
| **Optimistic locking (`@Version`) surfaced to the client** | Two adjusters can open the same claim. The client sends the `version` it saw; a mismatch returns 409, the UI reloads and tells the user. No silent lost updates and no pessimistic locks held across user think-time. | Last-write-wins; pessimistic locks |
| **Server-defined state machine** | Rules live in one place; the UI renders buttons from `allowedTransitions`, so the two cannot drift. | Client-side rules |
| **Async messaging via after-commit event** | Partner delivery is slow and can fail; it must not block or roll back the adjuster's action. API stores `PENDING` and returns 202; a listener delivers and marks `DELIVERED/FAILED`; the UI polls only while something is pending. Status changes, reserves and uploads stay synchronous because the adjuster needs immediate, consistent feedback. | Synchronous call to partner; full message broker (overkill here) |
| **File upload: file first, row second, compensate on failure** | Avoids a DB row pointing at a missing file; orphaned file is deleted if the DB write fails. Allow-list by extension, sanitised names, UUID storage names, path-traversal guard. | Blob in DB |
| **React + React Query + TypeScript** | The adjuster workflow is a data-heavy list/detail UI with lots of server state (filters, paging, refresh, mutations, invalidation). React Query gives caching, dedupe, background refresh, retry and `keepPreviousData` without a hand-rolled store; local UI state stays in components. Typed API models catch contract drift at compile time. | Angular (also a good fit, heavier setup for this size); Redux (unnecessary for server state) |
| **Plain CSS, no component library** | Keeps the bundle small and the code readable for a time-boxed exercise. | MUI / Ant Design |

### Failure handling

- **Partial writes**: each use case is one transaction (status + audit event commit together); upload compensates as above.
- **Stale data**: optimistic locking (409) plus background refetch every 30 s on the caseload and summary.
- **Slow / failed responses**: 10 s request timeout, retry on transient errors only (never on 4xx), consistent
  loading / error-with-retry states, mutation buttons disabled while pending, message drafts preserved on failure.

## Known gaps and what I would do next

1. **Authentication / authorisation** (adjuster identity is a dropdown; no per-market access control).
2. **Reassignment** of claims and bulk actions on the caseload.
3. **Aggregation at scale**: the dashboard aggregates in memory over one query; move to `GROUP BY` queries (or a read model) beyond a few thousand claims.
4. **Messaging reliability**: replace the in-process async listener with a transactional outbox + retry/dead-letter, and real inbound messages from partners.
5. **Documents**: virus scanning, content sniffing, object storage (S3), pre-signed downloads.
6. **Migrations**: Flyway instead of `ddl-auto: update`; PostgreSQL for production.
7. **FX conversion** for a single portfolio-wide exposure figure (needs a rates source and an as-of date).
8. **Test depth**: add Testcontainers/Postgres integration tests and Playwright end-to-end tests for the main adjuster flow.
9. **Observability**: structured logs with correlation IDs, metrics on message delivery and 409 rates.
10. **Optimistic UI / realtime**: push updates (SSE) instead of polling.
