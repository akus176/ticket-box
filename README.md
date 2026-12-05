# TicketBox

TicketBox is a Spring Boot, Next.js, PostgreSQL, Redis, and Nginx ticketing platform with organizer concert management, audience purchase flow, signed QR tickets, checker gate APIs, offline check-in sync, VIP CSV import, payment callbacks, AI artist bio review, caching, rate limiting, notifications, and sale-open waiting queues.

## Architecture at a glance

```mermaid
flowchart TB
    WebUser["Buyer / organizer browser"] --> Proxy["Nginx"]
    Checker["Expo checker app"] -->|"Online requests and scan sync"| Proxy
    Proxy -->|"Web pages"| Web["Next.js web"]
    Proxy -->|"API requests"| API["Spring Boot modular monolith"]
    API --> DB[("PostgreSQL: orders, stock, tickets")]
    API --> Redis[("Redis: waiting room, cache, rate limits")]
    API -->|"Checkout setup"| Payment["MoMo / VNPAY sandbox"]
    Payment -->|"Payment callback"| Proxy
```

One Spring Boot process handles the backend. PostgreSQL holds booking state; Redis meters entry and serves fast reads. The diagram focuses on booking and check-in access, so it omits AI and email integrations.

[Booking sequence, payment states, and database ERD](docs/architecture/README.md) · [Full documentation](docs/README.md)

## 1. Customer Web Portal

A Next.js-powered responsive web interface designed for a seamless booking experience under high-traffic events:
* **Concert Discovery:** Browse active concerts and inspect details, schedules, and real-time ticket availability.
* **Interactive SVG Seat Map:** Visual seat maps grouped by ticket zones (e.g., SVIP, VIP, CAT1, CAT2, GA) displaying near-real-time seat capacity.
* **FIFO Waiting Room:** A Redis-backed waiting queue that handles high-concurrency surge events, admitting buyers in controlled batches.
* **Secure Purchase Flow:** Integrates with sandbox versions of MoMo and VNPAY payment gateways, backed by durable server-side idempotency keys.
* **Real-time Notifications:** Displays Server-Sent Events (SSE) updates upon payment completion and generates secure, cryptographically signed (EdDSA/RS256) QR-code e-tickets.

## 2. Organizer Admin Dashboard

An administrative console for organizers to manage concerts, handle seat maps, and review operations:
* **Concert CRUD:** Set up, modify, publish, or cancel concerts and manage active statuses.
* **Ticket & Limit Constraints:** Set ticket prices, allocations, and enforce strict per-user limits to prevent scalper bot hoarding.
* **AI-Generated Artist Biography:** Upload artist press-kits (PDFs), extract text asynchronously, draft biographies via the NVIDIA Llama-3.1 API, and approve/reject drafts before public display.
* **VIP Guest CSV Import:** Asynchronous file watcher processes overnight CSV files, normalizes phone numbers, dedupes records, and updates database records with zero service downtime.
* **Analytics & Conflict Resolution:** Monitor ticket sales, check-in statistics, and resolve conflicts arising from offline gates.

## 3. Checker Mobile App

A React Native / Expo application built for venue entry checkers, supporting offline-first scenarios:
* **Local-First QR Validation:** Securely decrypts and verifies ticket cryptographic signatures offline using pre-cached public keys, checking against local SQLite storage.
* **Offline Batch Syncing:** Scan logs are queued locally during network dropouts and automatically synced with the backend Monolith server when connections recover.
* **Gate & Zone Enforcement:** Enforces entries based on the checker's specific gate/lane assignment and validates that the ticket belongs to an allowed zone.
* **VIP Gate Search:** Search and manually check in VIP guests from the imported sponsor list directly.

## 4. Technology Stack & Architectural Decisions

We detail the core technology choices, architectural style, module boundary enforcement, and consistency strategies:
1. **Architectural Style: Modular Monolith**
   * *Concept*: A single unified Spring Boot backend deployment enclosing cleanly bounded packages representing distinct domains (Concert, Order/Purchase, Payment, Check-In, AI Artist Bio, VIP CSV Import).
   * *Why chosen*: Simplifies deployment, development, local testing, and database schema migrations (handled via Flyway). It avoids the massive operational complexities of Microservices (such as distributed authentication, network latencies, tracing overhead, and complex saga transactions) while maintaining high-cohesion and low-coupling through internal packages/interfaces.
   * *Trade-offs/Risks*: Requires developer discipline to prevent circular cross-module database imports or violations of encapsulation boundary rules.
2. **Software Quality Attributes & System Design**
   * *High Cohesion & Low Coupling / Separation of Concerns*: Different domain boundaries (e.g., ticket purchasing and checker validation) communicate strictly through declared interfaces rather than sharing state directly.
   * *Information Hiding*: Data schemas and tables (like checker assignments or raw VIP guest lists) are isolated and accessible only via their specific module services.
   * *Consistency Strategy*:
     * **Strong Consistency**: Selected for high-risk transactional paths. Ticket availability decrements (`SELECT FOR UPDATE` or atomic conditional database operations) and duplicate check-in ticket validations enforce strict correctness to prevent double-selling or double-scanning.
     * **Eventual Consistency**: Selected for low-risk, asynchronous paths. Artist bio drafting, email delivery via the transactional outbox pattern, and scanning queue flushes from offline checker terminals converge eventually without locking the database.
     * **Weak Consistency**: Used for rate-limiting bucket lookups and non-blocking public counts (such as seat map display availability which relies on a cache with 10s TTL).

## 5. Architectural Mechanisms (Resilience & High-Load)

The system leverages several core architectural design patterns to guarantee high performance, stability, and graceful degradation:

| Mechanism | Concept / Description | When to Use | Benefits | Trade-offs & Risks |
| :--- | :--- | :--- | :--- | :--- |
| **Redis Caching (Cache-aside)** | Stores query results (e.g., concert listings, seating counts) in-memory. | High-read, low-write data paths. | Drastically drops API latency and protects PostgreSQL database from queries. | Stale data read risk (mitigated by 10s TTL & write invalidation). |
| **Virtual Waiting Queue** | Redis-backed FIFO room holding users in surges, admitting in metered batches. | Massive launch spikes (e.g., 80k users / 5 mins). | Prevents database/monolith overload; ensures ordering fairness. | Adds user checkout friction and queue token validation logic. |
| **Token Bucket Rate Limiting** | Caps requests using continuous-refill token buckets allowing brief bursts. | Protection against DDoS, scrapers, and spam bots. | Smooths traffic surges and ensures resource fairness. | May block active users. Handled with *fail-open* if Redis fails. |
| **Resilience4j Circuit Breaker** | Monitors external failure rates, tripping open to return quick fallback responses. | Unreliable third-party API dependencies (Payments, NVIDIA). | Stops thread pool starvation and cascading service downtime. | Requires fallback views (graceful degradation); hides transient errors. |
| **Timeout & Retry with Exponential Backoff** | Caps outgoing request duration and retries failures with growing delays. | Transient network-unstable APIs (AI generation, SMTP). | Tolerates and heals brief, transient network glitches. | Can worsen target API congestion unless paired with circuit breakers. |
| **Asynchronous Backpressure** | Throttles execution concurrency of heavy jobs using thread-bound queues. | Heavy CPU/Memory pipelines (PDF parsing, CSV importing). | Blocks memory overflow and API thread starvation. | Asynchronous processing lag; requires client status polling. |
| **Transactional Outbox & Idempotency** | Emits notifications within the main transactional block via a DB outbox table. | Order creations, payment callbacks, ticket issuance. | Guarantees at-least-once delivery with zero duplicate operations. | Storage database overhead for logs and idempotency history. |
| **Offline Check-in Gate Sync** | Local crypt-validation (EdDSA/RS256) on SQLite with bulk backend sync. | Unstable network environments at stadium entrances. | Zero entry downtime; check-in runs without connection. | Risk of scanning same ticket at two gates before sync (mitigated by gate scopes). |
## 6. Prerequisites

- Docker Desktop with WSL integration enabled, or Docker Engine inside WSL.
- Node.js 22+ for local smoke and load scripts.
- OpenSpec CLI available on `PATH` for change validation.
- Ports `8088`, `8080`, `3000`, `5432`, and `6379` free, or override them in `docker-compose.yml`.

Copy `.env.example` to `.env` for local overrides when needed. The defaults are usable for a local demo.

## 7. Run

From the repository root:

```sh
docker compose up --build
```

The public web app is served through Nginx at `http://localhost:8088`. The API is available through the same reverse proxy at `http://localhost:8088/api/**`; direct API and web service ports are also exposed at `http://localhost:8080` and `http://localhost:3000` for debugging.

If `8088` is already allocated, run with an alternate reverse-proxy port:

```sh
NGINX_PORT=18088 docker compose up --build
```

Flyway runs automatically when the API starts. The seed migrations create demo users, four published concerts, ticket types, seat maps, and published artist bios. A repeatable VIP CSV sample is stored in `import-samples/vip-guests-sample.csv`.

## 8. Seed Accounts

For a detailed breakdown of all seeded users, concerts, ticket layouts, and checker gate assignments, see [data/seed-data.md](data/seed-data.md).

## 9. Verification

Backend tests in Docker/WSL:

```sh
wsl docker run --rm -v "$(pwd)/api:/workspace" -w /workspace gradle:9-jdk25-alpine gradle --no-daemon --project-cache-dir /tmp/ticketbox-gradle-cache test
```

Frontend build:

```sh
wsl docker build -f ticketbox-web/Dockerfile -t ticketbox-web-final-check .
```

Compose build and runtime smoke:

```sh
wsl docker compose build api web
NGINX_PORT=18088 LOAD_USERS=20 sh scripts/verify-runtime-stack.sh
```

The default runtime smoke does not call the AI provider. To include the AI bio lifecycle (`upload -> DRAFT -> public hidden -> publish -> public visible`), set `NVIDIA_API_KEY` in local `.env` and run:

```sh
AI_BIO_SMOKE=true NGINX_PORT=18088 LOAD_USERS=20 sh scripts/verify-runtime-stack.sh
```

This AI smoke uses the real NVIDIA service, so it requires outbound network access from the API container and available provider quota. Increase `AI_BIO_SMOKE_TIMEOUT_MS` if generation is slow.

Queue/load simulation against a running stack:

```sh
LOAD_USERS=500 node scripts/load-purchase-queue.mjs
```

OpenSpec validation:

```sh
openspec validate ticketbox-platform --strict
```

The detailed lifecycle coverage lives in the backend integration tests:

- `TicketPurchaseIntegrationTest`: purchase idempotency, payment callbacks, expiry, refund-required late success, refund marking, inventory release, notification outbox.
- `QueueAdmissionIntegrationTest`: FIFO queue admission, admission-token enforcement, expiry, and rate bounds.
- `CheckinIntegrationTest`: checker assignments, local/offline replay semantics, duplicate conflicts, gate/zone enforcement, emergency audit, organizer conflict visibility, and VIP gate entry.
- `ArtistBioIntegrationTest`: PDF validation, AI provider mock handling, draft/public bio boundaries, failure storage, stale generation handling, and cache invalidation.
- `VipGuestImportServiceTest`: unknown event codes, partial row failure, duplicate/import idempotency, scoped deactivation, content-hash skip, archive movement, and entered preservation.
