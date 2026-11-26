<p align="center">
  <strong>English</strong> · <a href="README.pt-BR.md">Português (Brasil)</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mavis-logo-on-dark.png">
    <img src="assets/mavis-logo-on-light.png" alt="Mavis" width="320">
  </picture>
</p>

<p align="center">
  <strong>Instagram comment-to-DM automation — backend architecture and engineering notes</strong>
</p>

<p align="center">
  <img alt="Java 25" src="https://img.shields.io/badge/Java-25-orange">
  <img alt="Spring Boot 4" src="https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-Flyway-336791">
  <img alt="Meta Graph API" src="https://img.shields.io/badge/Meta%20Graph%20API-v27.0-0866FF">
</p>

---

This repository documents the backend of **Mavis**. It is a presentation and architecture reference — the application source code is not published here.

## Contents

1. [Overview](#overview)
2. [Core features](#core-features)
3. [Backend architecture](#backend-architecture)
4. [Technology stack](#technology-stack)
5. [Request and processing flow](#request-and-processing-flow)
6. [Webhook processing](#webhook-processing)
7. [Asynchronous message processing](#asynchronous-message-processing)
8. [Database design](#database-design)
9. [Security and reliability](#security-and-reliability)
10. [Engineering decisions](#engineering-decisions)
11. [Project structure](#project-structure)
12. [API overview](#api-overview)
13. [Testing](#testing)
14. [Technical challenges](#technical-challenges)
15. [Project status](#project-status)

---

## Overview

Creators and small businesses often ask their audience to *"comment a keyword to get the link"*. Answering each of those comments by hand does not scale.

Mavis lets the owner of an Instagram professional account connect it through Meta's login, define **automations** — one or more keywords plus a private message — and have the system reply privately to every person who comments one of those keywords. Every comment and every reply is recorded so the owner can follow what happened.

Behind that simple idea the backend deals with an external OAuth provider, signed webhooks, keyword matching, a persisted outbound queue, a background worker that talks to the Meta Graph API, delivery states and retries, and strict per-user data isolation.

## Core features

- **REST API** for managing users, automations and connected Instagram accounts.
- **JWT authentication** (stateless, HS256) with BCrypt-hashed passwords.
- **Instagram connection via Meta OAuth** — Facebook Login for Business with a login configuration and a one-time, expiring `state`.
- **Signed webhook intake** — comments delivered by Meta are accepted only with a valid HMAC-SHA256 signature.
- **Keyword matching** — accent- and case-insensitive, whole-word, deterministic tie-breaking.
- **Persisted message queue** in PostgreSQL, decoupling event intake from delivery.
- **Background worker** that sends Instagram *Private Replies* through the Meta Graph API.
- **Idempotency and duplicate prevention** at application and database level.
- **Delivery state machine with bounded retries** and explicit handling of uncertain outcomes.
- **Processing history** — every comment, matched automation and reply status.
- **Per-user data isolation** on every query.
- **Encrypted integration tokens** (AES-256-GCM) at rest.
- **User data deletion** — disconnect an Instagram account or delete the whole account and its data.

## Backend architecture

```mermaid
flowchart LR
  FE["Web frontend<br/>(server-side calls)"] -- "HTTPS + JWT" --> SEC
  subgraph Backend["Spring Boot application"]
    SEC["Security filter chain<br/>JWT validation"] --> API["REST controllers"]
    WHC["Webhook endpoint"] --> SIG["Signature validator<br/>HMAC-SHA256"]
    SIG --> WHS["Webhook service<br/>matching + persistence"]
    API --> SVC["Domain services"]
    SVC --> REPO["Spring Data repositories"]
    WHS --> REPO
    WRK["Scheduled worker"] --> SND["Message delivery service"]
    SND --> REPO
    SND --> GC["Meta Graph client"]
    SVC --> GC
  end
  REPO --> DB[("PostgreSQL<br/>Flyway-managed schema")]
  META["Meta / Instagram"] -- "comment events" --> WHC
  GC -- "Graph API" --> META
```

| Component | Responsibility |
|---|---|
| **Security filter chain** | Validates the bearer JWT (signature, issuer, expiry, subject) before any protected controller runs. |
| **REST controllers** | Translate HTTP into service calls. They read the user only from the token and validate request DTOs. |
| **Domain services** | Business rules and transaction boundaries (automations, OAuth, history, data deletion). |
| **Repositories** | Spring Data JPA interfaces; ownership filters are part of the queries. |
| **Webhook endpoint + validator** | Size limit, signature check and JSON parsing of Meta events. |
| **Webhook service** | Resolves the account, deduplicates, matches keywords and records the comment — and, when an automation matches, enqueues a delivery. It never calls Meta. |
| **Scheduled worker** | Polls the persisted queue and drives each delivery through its states. |
| **Meta Graph client** | The single place that talks to Meta: token exchange, account discovery, webhook subscription, private replies. Short timeouts, no redirects, errors normalised into typed failures. |
| **PostgreSQL** | System of record. The schema evolves only through versioned Flyway migrations. |

## Technology stack

| Category | Technology |
|---|---|
| Language | Java 25 |
| Framework | Spring Boot 4.1 (Spring Web MVC) |
| Security | Spring Security, OAuth2 Resource Server (JWT, HS256), BCrypt |
| Persistence | Spring Data JPA, Hibernate |
| Database | PostgreSQL |
| Migrations | Flyway (schema validated, never auto-generated) |
| Validation | Jakarta Bean Validation |
| JSON | Jackson |
| External integration | Meta Graph API v27.0 via Spring `RestClient` on the JDK HTTP client |
| Cryptography | JDK `javax.crypto` — AES-256-GCM, HMAC-SHA256 |
| Build | Maven (wrapper) |
| Testing | JUnit 5, Spring Boot Test, MockMvc, Mockito, Spring Security Test, real PostgreSQL test database |
| Infrastructure | Railway (application + managed PostgreSQL), Docker Compose for the local database |

## Request and processing flow

```mermaid
flowchart LR
  A["Instagram comment"] --> B["Meta webhook delivery"]
  B --> C["Signature + payload validation"]
  C --> D["Account lookup + deduplication"]
  D --> E["Keyword matching<br/>(active automations of that account)"]
  E --> F[("Comment record<br/>+ queued delivery")]
  F --> G["Scheduled worker"]
  G --> H["Reservation<br/>(optimistic lock)"]
  H --> I["Meta Graph API<br/>Private Reply"]
  I --> J[("Delivery state<br/>Sent / retry / failed / uncertain")]
  J --> K["History"]
```

1. **Event intake.** Meta posts the comment to the webhook. Everything up to persisting the comment happens synchronously inside that request, without any outbound call.
2. **Validation.** The raw body is size-limited and its signature is verified before it is parsed.
3. **Account and deduplication.** The event is tied to a connected account through the Instagram account ID; a comment ID that was already recorded is ignored.
4. **Matching.** The comment is compared with the keywords of the *active* automations of *that* account only.
5. **Persistence.** The comment (metadata only) and, on a match, a delivery record are written in the same transaction.
6. **Delivery.** The worker later reserves the delivery, calls the Graph API outside any database transaction and records the outcome, which becomes visible in the history.

## Webhook processing

- **Verification handshake.** A `GET` handshake answers Meta's challenge only when the configured verify token matches (constant-time comparison).
- **Signature.** Each `POST` must carry an `X-Hub-Signature-256` header. The HMAC is computed over the exact raw bytes received, not over re-serialised JSON, and compared in constant time. Missing or invalid signatures are rejected before parsing.
- **Payload.** Only `object = instagram` events and `comments` changes are processed; anything else is ignored without error.
- **Account resolution.** Comments for accounts that are not connected to Mavis are acknowledged and dropped.
- **Deduplication.** An existence check plus a unique constraint on the comment ID. If two deliveries of the same comment race, the constraint wins and the second one is treated as a duplicate.
- **Classification.** Each comment is recorded with one result: automation matched, no match, no usable text, or written by the account itself (never answered).
- **Matching rules.** Text is normalised (accents removed, lower case, punctuation collapsed) and keywords must appear as whole words, in order. If several automations match, the longest keyword wins, then the oldest automation.
- **Data minimisation.** The comment text is read in memory for matching and never stored.
- **Preparing delivery.** On a match, a delivery is created in the same transaction as the comment. Its initial state depends on whether automatic sending is enabled and on how old the comment is.

## Asynchronous message processing

Receiving a webhook and sending a message are deliberately two different processes, connected only through the database.

| Synchronous (webhook request) | Asynchronous (worker) |
|---|---|
| Validate, match, record the comment, enqueue the delivery | Reserve deliveries, call the Graph API, record outcomes, retry |
| No network calls to Meta | All outbound calls to Meta |
| Fails fast; Meta redelivers on server errors | Failures become persisted states, not HTTP errors |

**Worker.** A Spring `@Scheduled` component with a fixed delay polls the queue in small batches. The bean exists only when automatic sending is enabled by configuration, so the feature can be switched off without code changes. When it is off, matching still happens and deliveries wait in an *awaiting release* state.

**Delivery states.**

```mermaid
stateDiagram-v2
  [*] --> AWAITING_RELEASE: sending disabled or comment too old
  [*] --> PENDING: sending enabled and comment recent
  PENDING --> SENDING: reserved (optimistic lock)
  PENDING --> FAILED: automation paused/deleted, window expired, unusable token
  SENDING --> SENT: Meta accepted
  SENDING --> PENDING: safe-to-retry failure
  SENDING --> FAILED: rejected or attempts exhausted
  SENDING --> UNCERTAIN: outcome unknown or stuck
  SENT --> [*]
  FAILED --> [*]
  UNCERTAIN --> [*]
```

- **Reservation.** Before calling Meta, the worker re-checks the delivery in a short transaction: the automation is still active and still bound to the same account, the reply window has not expired, the message is valid and the stored token can be decrypted. Only then does it move to *sending* and increment the attempt counter. A version column prevents two workers from reserving the same row.
- **Retries.** A small, bounded number of attempts with increasing waits, applied only to failures where resending is known to be safe.
- **Uncertain outcomes.** If the result of a call cannot be determined — or a delivery stays in *sending* for too long — it is marked *uncertain* and **never resent automatically**. A missed reply is preferred over a duplicate private message.
- **Token problems.** An invalid-token response marks the connected account as needing reconnection instead of retrying forever.

## Database design

Simplified view of the main tables and the relationships defined in the migrations:

```mermaid
erDiagram
  USERS ||--o{ AUTOMATIONS : owns
  USERS ||--o{ INSTAGRAM_ACCOUNTS : connects
  USERS ||--o{ META_AUTHORIZATIONS : grants
  USERS ||--o{ OAUTH_STATES : starts
  META_AUTHORIZATIONS ||--o{ INSTAGRAM_ACCOUNTS : covers
  INSTAGRAM_ACCOUNTS ||--o{ AUTOMATIONS : "runs on"
  AUTOMATIONS ||--o{ KEYWORDS : has
  INSTAGRAM_ACCOUNTS ||--o{ RECEIVED_COMMENTS : receives
  RECEIVED_COMMENTS ||--o| MESSAGE_DELIVERIES : "at most one"
```

- **One delivery per comment** is enforced by a unique constraint, which is what makes duplicate replies structurally impossible.
- **Ownership in the schema.** An automation references its Instagram account through a composite key that includes the owner, so the database itself rejects linking an automation to another user's account.
- **Cascades in the database.** Deleting an account removes its comments and deliveries through `ON DELETE` rules, which keeps data deletion a single transactional operation.
- **Schema evolution.** Twelve versioned Flyway migrations; Hibernate only *validates* the schema at startup, so the application refuses to start if code and database disagree.

## Security and reliability

| Mechanism | What it does |
|---|---|
| JWT authentication | Stateless HS256 tokens with mandatory expiry and a numeric subject; the user identity always comes from the token. |
| BCrypt | Passwords are stored only as BCrypt hashes. |
| Per-user isolation | Every read and write is scoped to the authenticated user in the repository query; foreign resources answer *not found*. |
| Encrypted integration tokens | Meta access tokens are encrypted with AES-256-GCM, with associated data bound to the owner so a copied value cannot be decrypted under another user. |
| OAuth `state` | Random, stored only as a hash, bound to the user, single-use and short-lived. |
| Webhook signature | HMAC-SHA256 over the raw body, constant-time comparison, body size limit. |
| Duplicate prevention | Application checks plus unique constraints for comments and deliveries. |
| Optimistic locking | Version column on deliveries. |
| Bounded retries | Only for safe failures, with backoff. |
| Uncertain outcomes | Never resent automatically. |
| Input validation | Bean Validation on every request DTO, aligned with the matching engine and delivery limits. |
| Error handling | RFC 9457 `problem+json` responses; unexpected errors are logged without messages or stack traces that could carry data or credentials. |
| Secret-free logs | Configuration objects and DTOs override `toString` to hide sensitive fields; outbound HTTP errors that embed URLs are discarded. |

## Engineering decisions

**The webhook never sends the message.** Meta expects fast webhook responses and redelivers on errors. Calling the Graph API inside the webhook would couple Meta's retries to Meta's own latency and failures. Recording the event and enqueuing a delivery keeps intake fast and makes every outcome inspectable.

**A queue in PostgreSQL instead of a message broker.** The volume is modest and the data already lives in PostgreSQL. A table with explicit states gives durability, transactional enqueueing together with the comment, and a history for free, without operating another service.

**Idempotency belongs in the database.** Application-level checks are fast but racy; unique constraints make "one record per comment" and "one delivery per comment" hold even under concurrent deliveries.

**States over flags.** Delivery is modelled as a state machine — awaiting release, pending, sending, sent, failed, uncertain — each with a reason. This turns operational questions ("why didn't this person get a DM?") into a database query and a line in the history page.

**No network calls inside transactions.** Reservation and result recording are separate short transactions around the Graph API call, so a slow external call never holds database locks.

**Prefer a missed message to a duplicate one.** When the outcome of a call is unknown, the system stops instead of retrying.

**Isolation by construction.** Controllers never accept a user ID from the request body or URL; services always pass the token's subject into ownership-scoped queries, and the schema enforces ownership where it matters most.

**Sending is a deploy-level switch.** The worker bean is created conditionally, so automatic sending can be disabled in an environment without touching code; deliveries are still recorded and simply wait.

## Project structure

```
backend/
├── config/        Security, JWT encoder/decoder, password hashing, environment guards
├── security/      Token issuing
├── exception/     Domain exceptions and the global error handler
├── user/          Sign-up, login, current user
├── automation/    Automation CRUD and the keyword-matching engine
├── instagram/     Meta OAuth, connected accounts, Graph API client, token encryption
├── webhook/       Signed event intake, classification, comment records
├── mensagem/      Delivery queue, worker and delivery state machine
├── historico/     Consolidated history queries
└── privacidade/   Account disconnection and user data deletion
```

Each feature package contains its own controllers, services, DTOs, entities and repositories, so a change to one capability usually stays inside one directory.

## API overview

| Area | Endpoints |
|---|---|
| Authentication | `POST /api/auth/login` |
| Users | `POST /api/usuarios` (sign-up), `GET /api/usuarios/me`, `DELETE /api/usuarios/me` (delete account, password-confirmed) |
| Automations | `GET`, `POST /api/automacoes`; `GET`, `PUT`, `DELETE /api/automacoes/{id}`; `PATCH /api/automacoes/{id}/ativa` |
| Instagram integration | `POST /api/instagram/conexoes` (start OAuth), `POST /api/instagram/conexoes/confirmar` (complete OAuth), `GET /api/instagram/contas`, `DELETE /api/instagram/contas/{id}` (disconnect) |
| History | `GET /api/historico` (paginated) |
| Webhooks | `GET` / `POST` on the Instagram webhook endpoint (public, signature-verified) |

All `/api` routes except sign-up and login require a bearer token. Errors use `application/problem+json`.

## Testing

The backend has a suite of roughly fifty test classes (around four hundred test cases), split by intent:

- **Controller tests** with MockMvc and mocked services — routing, validation, status codes, and an extensive security suite covering valid, expired, forged and malformed tokens.
- **Service unit tests** — automation rules, OAuth `state` lifecycle, keyword matching, delivery state transitions, token encryption.
- **Integration tests against a real PostgreSQL test database** — repositories, migrations, history queries, OAuth completion, and data deletion including database cascades and cross-user isolation.
- **Meta client tests** — response parsing, pagination guards, private reply success and failure classification, all with mocked HTTP.
- **Webhook tests** — signature verification, body limits, account isolation and end-to-end processing.
- **Worker and end-to-end flow tests** — webhook to delivery to (mocked) Graph API to final state, including disabled sending, missing encryption key, retries, uncertain outcomes and invalid tokens.

Test configuration forces a dedicated test database and disables real sending, so the suite cannot reach production data or Meta.

## Technical challenges

- **Exactly-once behaviour on an at-least-once channel.** Webhooks can be redelivered and arrive concurrently; correctness relies on unique constraints and on never retrying uncertain sends, not on timing.
- **External API failure modes.** Distinguishing "not sent", "rate limited", "rejected" and "unknown" determines whether a retry is safe, which is why Graph API errors are normalised into typed failures.
- **Signature verification.** It has to run over the exact bytes received; parsing first and re-serialising would break it.
- **OAuth with business assets.** The login produces a business-integration token and the connected accounts come from the assets the business assigned, which shapes how accounts are discovered and owned.
- **Keeping secrets out of observability.** Logs, error responses and `toString` implementations were designed so tokens, signatures and comment text never appear.
- **Data deletion as a first-class feature.** Removing an account, its automations, comments, deliveries and tokens in one transaction relies on the cascade rules defined in the schema.

## Project status

Mavis is an MVP running in production. The full flow — connecting an Instagram account, creating an automation, receiving a real comment through the webhook and delivering a private reply — has been validated end to end in that environment.

Current state and known limitations:

- The app is going through Meta App Review; until approval it can only be used with accounts that have a role in the Meta app.
- Automatic sending is controlled by a deployment switch and is off by default; the worker is global to the deployment rather than per user.
- Meta access tokens are not refreshed automatically; an invalid token marks the account for reconnection.
- There is no health-check endpoint or per-user quota yet.

---

<sub>Mavis is an independent project and is not affiliated with Meta or Instagram. This repository contains documentation only.</sub>
