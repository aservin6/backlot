# Backlot

Backlot is the working name for a new public platform for indie film people to discover each other, share creative profiles, find opportunities, and make contact.

The previous project name, Indiecosm, is retired. Backlot is a ground-up rewrite focused on stronger backend boundaries, production architecture discipline, and long-term maintainability.

## Product Direction

Backlot is fundamentally a creative network for indie film people.

The v1 product is focused on:

- user accounts and authentication
- public creative profiles
- role and discipline discovery
- coarse location-based discovery
- gigs and casting calls
- simple applications / expressions of interest
- gated messaging through message requests
- notifications
- reporting, moderation, admin tools, and audit logging

The v1 product is not focused on:

- project management
- team dashboards
- group systems
- fundraising
- advanced collaboration tooling
- real-time presence
- recommendation algorithms
- advanced social feeds
- production company systems

Those areas may be explored later after the core discovery and contact loop is stable.

## Core Product Loop

1. A user creates an account.
2. The user builds one public creative profile.
3. The user adds roles, disciplines, location, and portfolio links.
4. Users discover each other through profile search and opportunity discovery.
5. Users post or find gigs and casting calls.
6. Users apply, message, or request contact.
7. Notifications bring users back into the platform.

## Current Architecture Decisions

Frontend:

- Svelte / SvelteKit
- frontend consumes the Go API only
- no direct database access from the frontend
- no hidden second backend inside SvelteKit beyond thin proxying if needed

Backend:

- Go
- REST API
- OpenAPI contract for frontend/backend integration
- modular monolith organized by domain / feature
- PostgreSQL
- explicit SQL control with `pgx`, `sqlc`, and migrations

Infrastructure direction:

- Dockerized Go API
- PostgreSQL
- separate API and worker processes
- lightweight Postgres-backed job/outbox pattern
- no Kubernetes or microservices for v1

## Backend Module Direction

Backlot should use a domain-oriented modular monolith.

Expected backend modules:

- `auth`
- `accounts`
- `profiles`
- `opportunities`
- `applications`
- `messaging`
- `notifications`
- `moderation`
- `admin`
- `platform`

Shared platform concerns may include:

- configuration
- database connection and transactions
- HTTP middleware
- logging
- email delivery
- object storage
- job processing
- OpenAPI generation

## Confirmed Domain Decisions

### Users and Profiles

- One user owns one primary creative profile in v1.
- Production companies, teams, and groups are deferred.
- Future groups may require verification, paid access, or admin approval to prevent spam and abuse.

### Opportunities

- Gigs and casting calls share a common `Opportunity` model.
- `Opportunity` should support a type such as `gig` or `casting_call`.
- Shared behavior includes creation, discovery, application, lifecycle status, and moderation.

### Applications

- v1 applications are simple message-based expressions of interest.
- A structured application form builder is deferred.
- Applications should have status tracking.

### Messaging

- Messaging uses a request gate.
- A user can send an initial message request.
- The recipient can accept, decline, ignore, block, or report.
- Once accepted, the conversation becomes open.
- Users should not be able to repeatedly spam message requests.

### Location

- Exact addresses are not collected or shown on profiles.
- Browser/device location services should not be required.
- Profiles and opportunities use coarse location data:
  - city
  - region/state
  - country
  - remote availability
- Users should be prompted to select a relevant location or remote preference for better discovery.

### Media and Portfolio

- v1 should avoid broad direct media hosting.
- Hosted uploads are limited to assets such as profile avatars and banners.
- Portfolio content should start as external links or embeds.
- Direct portfolio media uploads, file scanning, transcoding, and storage-cost planning are deferred.

### Authentication

- Email/password authentication.
- Email verification required.
- Magic email/login link support.
- Full forgot password and reset password flow.
- OAuth is deferred until the auth foundation is stable.
- Sessions are stored server-side in Postgres.
- Browser sessions use secure HTTP-only cookies.
- Auth tokens should be stored hashed, not plaintext.

### Authorization

- v1 uses simple global roles:
  - `user`
  - `moderator`
  - `admin`
- Resource ownership and domain authorization rules are enforced in backend services.
- A complex permission matrix is deferred.

### Moderation

- Reporting and moderation are first-class v1 concerns.
- Reports can target multiple allowed resource types:
  - profile
  - opportunity
  - message
  - application
- Moderator/admin actions should be audited.
- Public user-facing content should use status-based removal or soft deletion rather than hard deletion.

### Notifications

- Notifications are stored in PostgreSQL.
- v1 supports in-app notification history and unread counts.
- Polling/refreshing is acceptable for v1.
- Real-time delivery can be added later.

### Background Jobs

- Backlot should use a lightweight Postgres-backed job/outbox pattern.
- Initial job use cases:
  - verification emails
  - password reset emails
  - magic login emails
  - notification fanout
- A separate worker process can run from the same Go codebase.
- No external queue service is required for v1.

## Deferred Architecture Concerns

The following should be designed later when the core system is stable:

- OAuth providers
- production company or group ownership models
- paid group creation or verification flows
- direct portfolio media hosting
- video processing and transcoding
- real-time messaging
- advanced search service such as Meilisearch, Typesense, Algolia, or OpenSearch
- recommendation systems
- public analytics
- team collaboration dashboards

## Planning Status

This repository is currently in planning mode.

No application code has been written yet. The immediate goal is to establish a strong foundation for:

- backend/API architecture
- core data models
- service boundaries
- authorization and moderation rules
- operational concerns
- implementation planning

