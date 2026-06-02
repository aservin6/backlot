# Backlot Implementation Slices

These slices are a working implementation guide, not a fixed roadmap. Adjust them as the product, schema, and engineering constraints become clearer.

The priority is a durable backend, API contract, and data model foundation. Frontend work should prove flows and integration, not drive architecture. Fancy tooling, advanced UI polish, and non-essential automation can wait.

## Current Working Stack

- Backend: Go with Gin
- API: REST, preferably described with OpenAPI as routes stabilize
- Database: PostgreSQL
- Cache / rate limiting: Redis
- Infrastructure: Docker / Docker Compose for local development
- Frontend: Svelte / SvelteKit with Tailwind
- Data access: undecided; keep SQL/data-access boundaries clean so `pgx`, `sqlc`, or an ORM can be adopted without rewriting domain logic

## Guiding Principles

1. Build vertical slices around real product workflows, but establish shared backend foundations first.
2. Keep business rules in backend services, not handlers or frontend pages.
3. Treat database schema design as a first-class product decision.
4. Enforce authorization, ownership, moderation state, and rate limits at the API layer.
5. Prefer simple, observable systems over clever abstractions.
6. Avoid premature frontend polish until core flows are stable.
7. Do not introduce project management, groups, company ownership, real-time presence, or recommendation systems in v1.

---

## Slice 0 — Product, Domain, and API Baseline

### Goal
Create enough shared structure to prevent early backend drift.

### Backend / Data Tasks
- Define core domain vocabulary:
  - user
  - account
  - profile
  - opportunity
  - application
  - message request
  - conversation
  - notification
  - report
  - moderation action
- Define global IDs, timestamp conventions, soft-delete/status conventions, and pagination style.
- Decide API response envelope/error format.
- Decide authentication cookie/session conventions.
- Draft the first OpenAPI skeleton for health, auth, profiles, and opportunities.

### Frontend Tasks
- Create only enough frontend structure to call the API and display basic pages.
- Avoid complex component systems at this stage.

### Acceptance Criteria
- A shared API/error/pagination convention exists.
- Initial resource names and relationships are documented.
- Open decisions are listed instead of hidden in code.

---

## Slice 1 — Local Infrastructure and Backend Skeleton

### Goal
Make the backend runnable, testable, and ready for real feature work.

### Backend / Data Tasks
- Create Go/Gin API service.
- Add Docker Compose for:
  - API
  - PostgreSQL
  - Redis
- Add configuration loading for local/dev/prod-like environments.
- Add health endpoints:
  - API liveness
  - database readiness
  - Redis readiness
- Add structured logging.
- Add migration mechanism for PostgreSQL.
- Add basic request middleware:
  - request ID
  - logging
  - panic recovery
  - CORS configuration
  - secure headers where applicable
- Establish project/module layout around domain boundaries.

### Frontend Tasks
- Create SvelteKit app if not already present.
- Add environment configuration for API base URL.
- Add one basic API connectivity page or check.

### Acceptance Criteria
- `docker compose up` can run API, Postgres, and Redis locally.
- API exposes health/readiness endpoints.
- Database migrations can be applied and rolled forward.
- No product feature depends on manual database setup.

---

## Slice 2 — Accounts, Authentication, and Sessions

### Goal
Build a secure account foundation before public user features.

### Backend / Data Tasks
- Model core auth tables:
  - users/accounts
  - credentials
  - sessions
  - email verification tokens
  - password reset tokens
  - magic login tokens
- Store auth/session/token secrets hashed, not plaintext.
- Implement email/password registration.
- Implement login/logout.
- Implement server-side sessions in PostgreSQL with secure HTTP-only cookies.
- Implement email verification flow.
- Implement forgot/reset password flow.
- Implement magic login link flow if feasible in this slice; otherwise leave schema-ready.
- Add Redis-backed rate limiting for auth-sensitive endpoints.
- Add middleware for authenticated routes.
- Add current-user endpoint.

### Frontend Tasks
- Basic pages/forms for:
  - register
  - login
  - logout
  - verify email
  - forgot/reset password
- Minimal authenticated layout state.

### Acceptance Criteria
- Users can register, verify email, log in, maintain a session, and log out.
- Password reset works end-to-end.
- Auth endpoints are rate limited.
- Session cookies are HTTP-only and configured securely for environment.

---

## Slice 3 — Core Profile Data Model and Public Profiles

### Goal
Allow every user to own one public creative profile.

### Backend / Data Tasks
- Model profile tables:
  - profiles
  - profile roles/disciplines
  - profile locations
  - portfolio links
  - avatar/banner asset references, if upload support exists later
- Enforce one primary profile per user for v1.
- Add coarse location fields:
  - city
  - region/state
  - country
  - remote availability
- Add profile visibility/status fields.
- Implement profile CRUD for the owner.
- Implement public profile read endpoint.
- Enforce ownership authorization in backend services.
- Add moderation-ready status fields rather than hard deletes.

### Frontend Tasks
- Basic profile editor.
- Basic public profile page.
- Basic account/profile navigation.

### Acceptance Criteria
- Authenticated users can create and update one profile.
- Public profiles are readable only when in a public/active state.
- Ownership rules are enforced by the backend.

---

## Slice 4 — Discovery Foundations

### Goal
Make profiles discoverable through simple, reliable backend queries.

### Backend / Data Tasks
- Add profile search/list endpoint with filters for:
  - role/discipline
  - city/region/country
  - remote availability
  - keyword, if practical with PostgreSQL search
- Add pagination and sorting.
- Add database indexes for expected filters.
- Consider Redis caching only for safe, high-value repeated discovery queries.
- Avoid external search engines in v1 unless PostgreSQL becomes a clear blocker.

### Frontend Tasks
- Basic profile discovery page.
- Filter controls for role/discipline and coarse location.

### Acceptance Criteria
- Users can discover profiles by role/discipline and location.
- Queries are paginated and indexed.
- API behavior is documented in the OpenAPI contract.

---

## Slice 5 — Opportunities: Gigs and Casting Calls

### Goal
Support posting and discovering opportunities through one shared model.

### Backend / Data Tasks
- Model opportunities with a shared table/type:
  - type: `gig` or `casting_call`
  - owner user/profile
  - title
  - description
  - role/discipline tags
  - location fields
  - remote availability
  - compensation fields/status
  - lifecycle status
  - moderation status
- Implement create/update/delete-or-close endpoints for owners.
- Implement public opportunity detail endpoint.
- Implement opportunity search/list endpoint.
- Enforce owner authorization and moderation visibility.
- Add relevant indexes.

### Frontend Tasks
- Basic opportunity creation/edit form.
- Basic opportunity list/search page.
- Basic opportunity detail page.

### Acceptance Criteria
- Users can post gigs or casting calls.
- Public users can browse active, approved/visible opportunities.
- Owners can edit or close their own opportunities.

---

## Slice 6 — Applications / Expressions of Interest

### Goal
Allow users to express interest in opportunities without building complex form tooling.

### Backend / Data Tasks
- Model applications:
  - opportunity
  - applicant user/profile
  - message/body
  - status
  - timestamps
- Prevent duplicate active applications from the same user to the same opportunity.
- Implement apply endpoint.
- Implement applicant application list.
- Implement opportunity owner application list.
- Implement status changes by opportunity owner.
- Add notification events for application submitted/status changed.

### Frontend Tasks
- Apply form on opportunity detail page.
- Applicant dashboard/list.
- Owner-facing application list with status controls.

### Acceptance Criteria
- Users can apply to opportunities with a simple message.
- Owners can review and update application status.
- Duplicate/spam applications are constrained.

---

## Slice 7 — Message Requests and Conversations

### Goal
Add gated contact without enabling spam.

### Backend / Data Tasks
- Model message requests:
  - sender
  - recipient
  - initial message
  - status: pending/accepted/declined/ignored/blocked/reported
- Model conversations and messages after acceptance.
- Enforce message request uniqueness/rate limits between users.
- Implement send request endpoint.
- Implement accept/decline/ignore/block/report endpoints.
- Implement conversation list and message send/read endpoints for accepted conversations.
- Add Redis-backed rate limits for message request creation.
- Add notification events for message requests and accepted conversations.

### Frontend Tasks
- Basic message request UI.
- Basic inbox/conversation UI.
- Keep styling minimal.

### Acceptance Criteria
- Users cannot freely spam direct messages.
- Conversations only open after accepted message requests.
- Backend enforces all messaging state transitions.

---

## Slice 8 — Notifications and Background Jobs

### Goal
Support async email and in-app notification workflows without external queue complexity.

### Backend / Data Tasks
- Model notifications:
  - recipient
  - type
  - payload/reference
  - read state
  - timestamps
- Model jobs/outbox table for background work.
- Implement worker process from same Go codebase.
- Add job handlers for:
  - verification emails
  - password reset emails
  - magic login emails
  - notification fanout
- Add in-app notification list and unread count endpoints.
- Add mark-read endpoint.
- Use polling for v1; no real-time delivery yet.

### Frontend Tasks
- Notification count indicator.
- Notification list page/dropdown.

### Acceptance Criteria
- Email-related work can be queued and processed by a worker.
- Notifications are persisted and can be read/marked read.
- API and worker can run as separate processes using the same codebase.

---

## Slice 9 — Reporting, Moderation, Admin, and Audit Logging

### Goal
Make trust and safety a first-class backend capability before launch.

### Backend / Data Tasks
- Model reports targeting allowed resource types:
  - profile
  - opportunity
  - message
  - application
- Model moderation actions and audit log entries.
- Add report creation endpoints.
- Add moderator/admin role checks.
- Add moderation queues for reported content.
- Add actions such as:
  - hide/remove content by status
  - restore content
  - warn user
  - suspend user
  - resolve report
- Ensure moderation actions are audited.
- Avoid hard deletion for user-facing public content unless legally required.

### Frontend Tasks
- Basic report buttons/forms.
- Minimal admin/moderation pages.

### Acceptance Criteria
- Users can report supported content types.
- Moderators/admins can review and act on reports.
- Every moderation/admin action leaves an audit trail.

---

## Slice 10 — API Hardening, Data Integrity, and Operational Readiness

### Goal
Stabilize the backend before expanding product scope.

### Backend / Data Tasks
- Review database constraints, foreign keys, indexes, and cascade behavior.
- Add service-level tests around authorization and state transitions.
- Add integration tests for critical API flows.
- Add consistent validation for request bodies and query parameters.
- Finalize OpenAPI coverage for v1 endpoints.
- Add rate limits for high-risk endpoints beyond auth/messaging.
- Add basic cache invalidation rules if Redis caching is used.
- Add backup/restore notes for PostgreSQL.
- Add environment-specific security checklist.

### Frontend Tasks
- Improve error handling for API failures.
- Add loading/empty states where needed.
- Keep visual polish secondary to correctness.

### Acceptance Criteria
- Critical flows are covered by tests.
- API contract matches implemented endpoints.
- Authorization and moderation rules are tested.
- The app can be run and operated predictably in a production-like environment.

---

## Slice 11 — Frontend Completion and UX Pass

### Goal
Turn stable backend flows into a coherent but still modest v1 user experience.

### Backend / Data Tasks
- Fix API gaps discovered during frontend integration.
- Avoid adding major new backend concepts unless required for v1 completion.

### Frontend Tasks
- Complete main user flows:
  - onboarding
  - profile editing
  - profile discovery
  - opportunity posting
  - opportunity discovery
  - applications
  - message requests
  - notifications
  - reporting
- Apply Tailwind styling consistently.
- Add responsive layout basics.
- Improve form validation and API error display.

### Acceptance Criteria
- A user can complete the core product loop end-to-end.
- UI is usable and consistent, even if not heavily polished.
- No frontend route bypasses backend authorization or data rules.

---

## Suggested Build Order

1. Slice 0 — Product, Domain, and API Baseline
2. Slice 1 — Local Infrastructure and Backend Skeleton
3. Slice 2 — Accounts, Authentication, and Sessions
4. Slice 3 — Core Profile Data Model and Public Profiles
5. Slice 4 — Discovery Foundations
6. Slice 5 — Opportunities
7. Slice 6 — Applications
8. Slice 8 — Notifications and Background Jobs
9. Slice 7 — Message Requests and Conversations
10. Slice 9 — Reporting, Moderation, Admin, and Audit Logging
11. Slice 10 — API Hardening, Data Integrity, and Operational Readiness
12. Slice 11 — Frontend Completion and UX Pass

Messaging can move earlier if contact becomes the primary validation goal, but auth, profiles, opportunities, and applications should come first.

## Major Decisions to Revisit During Implementation

- Data access approach: raw `pgx`, `sqlc`, lightweight repository layer, or ORM.
- OpenAPI generation workflow.
- Exact session expiration and refresh behavior.
- Email provider and local email testing strategy.
- Object storage strategy for avatars/banners.
- PostgreSQL full-text search vs. later external search service.
- Redis usage boundaries: rate limiting first, caching only when useful.
- Moderation status model across profiles, opportunities, messages, and applications.
