# RoomKeeper: Project Overview

A full walkthrough of the RoomKeeper hotel booking backend: what it is, how it's built, what was done week by week, how it's tested, monitored, and deployed, and what's still open.

*Written 2026-11-03, at commit `daae392` on `main`.*

---

## Contents

1. [What RoomKeeper is](#1-what-roomkeeper-is)
2. [Tech stack](#2-tech-stack)
3. [Architecture](#3-architecture)
4. [Data model](#4-data-model)
5. [API surface](#5-api-surface)
6. [Booking lifecycle](#6-booking-lifecycle)
7. [The four hard problems](#7-the-four-hard-problems)
8. [Redis: what it does and doesn't do](#8-redis-what-it-does-and-doesnt-do)
9. [Pricing and search](#9-pricing-and-search)
10. [Security](#10-security)
11. [Resilience](#11-resilience)
12. [Monitoring and observability](#12-monitoring-and-observability)
13. [Testing](#13-testing)
14. [Performance and benchmarks](#14-performance-and-benchmarks)
15. [CI/CD and supply chain](#15-cicd-and-supply-chain)
16. [Deployment](#16-deployment)
17. [Work done: timeline](#17-work-done-timeline)
18. [Development workflow](#18-development-workflow)
19. [Known limitations and open items](#19-known-limitations-and-open-items)
20. [Running it locally](#20-running-it-locally)
21. [Further reading](#21-further-reading)

---

## 1. What RoomKeeper is

RoomKeeper is a hotel booking backend in Java 25 and Spring Boot 4, built test-first. It isn't trying to have the most endpoints. It goes deep on the problems real booking systems get wrong:

- **Selling the last room twice** when two guests book at the same moment.
- **Charging or refunding twice** when clients retry and Stripe redelivers webhooks.
- **Holds that never release** when a guest abandons checkout.
- **Side effects lost or sent twice**, such as confirmation emails and refunds.

Each has a design decision behind it, alternatives that were considered and rejected, and an integration test that proves it.

**Scope.** Guests search hotels by city and dates, hold rooms for 10 minutes, add guests, pay through Stripe Checkout (test mode), and cancel under a refund policy. Hotel managers create hotels and room types, manage per-night inventory, and see bookings and revenue reports. Admins approve hotels before they go on sale. Guests can join a waitlist for a sold-out stay.

**Non-goals** (from the design doc): no frontend (Swagger UI is the client), no microservices (a modular monolith is the honest choice at this size), no real money, and no reviews, messaging, maps, or image uploads.

**Size at a glance**

| Measure | Value |
| --- | --- |
| Production code | 236 Java files, about 11,400 lines |
| Test code | 54 unit test classes (`*Test`) and 81 integration test classes (`*IT`), about 15,300 lines |
| Database migrations | 17 (V1 to V17) |
| Commits | 175 (74 `feat`, 28 `test`, 25 `fix`, 14 `refactor`, 14 `docs`, 12 `build`, 7 `ci`) |
| Built | 2026-10-25 to 2026-11-01 (8-week plan plus stretch goals) |
| Coverage floor | 94% lines, 83% branches overall; 100% on domain classes |
| Mutation score | 93%, test strength 100% (PIT, domain classes) |

---

## 2. Tech stack

Everything is mainstream on purpose, so the interesting part is how it's used.

| Layer | Choice | Version | Why |
| --- | --- | --- | --- |
| Language | Java (LTS) | 25 | Records, sealed types, virtual threads (and the pinning fix) |
| Framework | Spring Boot, Spring Web MVC, Spring Security (OAuth2 resource server for JWT) | 4.1.2 | Production-style structure |
| Database | PostgreSQL | 18 | Row locks, check constraints, partial indexes, `SKIP LOCKED` |
| Persistence | Spring Data JPA, Flyway | Boot-managed | Versioned migrations, never edited once applied |
| Cache and coordination | Redis, Spring Data Redis (Lettuce) | 8 | Rate limits, idempotency, caches, job leases, refresh tokens, outbox streams |
| Payments | Stripe Java SDK, test mode | 34.0.0 | Checkout sessions, signed webhooks, refunds |
| API docs | springdoc-openapi | 3.1.1 | Swagger UI as the client |
| Mapping | MapStruct | 1.6.3 | Entities never leave the service layer |
| Metrics | Micrometer, Prometheus, Grafana | Prom 3.15, Grafana 13.2 | Business metrics, not only HTTP latency |
| Testing | JUnit 5, AssertJ, Mockito, Testcontainers, REST Assured, Awaitility | REST Assured 6.3.0 | Real Postgres and Redis in tests; no H2 |
| Quality gates | JaCoCo, PIT | 0.8.15, 1.30.1 | Coverage floors and mutation testing |
| Load testing | k6 (in Docker) | 2.2.0 | Booking, locking, and thread-model benchmarks |
| Build | Maven wrapper, multi-stage Dockerfile (Temurin 25 JRE Alpine) | | Layered image, non-root user |
| CI | GitHub Actions, CodeQL, Grype, Dependabot | Grype 0.121 | Tests, image scan, SBOM and provenance |
| Hosting | Render (app, Key Value), Neon (Postgres) | Free tiers | Live Swagger link |

---

## 3. Architecture

A **modular monolith**, packaged by feature under `com.roomkeeper`:

| Package | Responsibility |
| --- | --- |
| `auth` | Signup, login, JWT issuing, refresh-token families, logout |
| `user` | Profile, saved guests, a user's bookings |
| `hotel` | Hotels and room types, activation, approval and moderation |
| `inventory` | One row per room type per night; admin over date ranges; the yearly roll job |
| `search` | Availability search, hotel info, caches, cheapest-price (`hotel_min_price`) upkeep |
| `pricing` | The rule chain: base, surge, occupancy, weekend, holiday |
| `booking` | Holds, guests on bookings, hold expiry, cancellation policy, waitlist |
| `payment` | Stripe client, checkout sessions, webhooks, refunds |
| `outbox` | Transactional outbox, relay into Redis Streams, readers, sweeper, consumers |
| `common` | Errors (RFC 9457), idempotency, rate limiting, metrics, security, validation, web |

```
                  ┌──────────────────────────── RoomKeeper (Spring Boot) ───────────────────────────┐
 Client ──HTTPS──▶│ :8080  Security filter chain → RateLimitFilter → IdempotencyFilter → controllers │
 (Swagger UI)     │         auth · user · hotel · inventory · search · booking · payment            │
                  │                                                                                  │
 Stripe ─webhook─▶│ /webhook/payment (signature checked, no JWT)                                    │
                  │                                                                                  │
                  │ Scheduled jobs (one instance runs each, by Redis lease):                         │
                  │   hold expiry (1 min) · inventory roll (hourly) · outbox safety poll (30 s)      │
                  │                                                                                  │
 Prometheus ─────▶│ :8081  Actuator: health, info, prometheus  (private port, never published)      │
                  └────────────┬───────────────────────────────────────────────┬────────────────────┘
                               │ JDBC (Hikari, 10 conns)                        │ Lettuce
                       ┌───────▼────────┐                               ┌───────▼───────┐
                       │  PostgreSQL 18 │  source of truth:             │   Redis 8     │ speed and protection:
                       │                │  inventory, bookings,         │               │ caches, rate limits,
                       │                │  payments, outbox             │               │ idempotency, leases,
                       └────────────────┘                               └───────────────┘ tokens, outbox streams
```

**Rules that shape the code** (from `CLAUDE.md`):

- Postgres is the source of truth for inventory and bookings. Redis is for speed and protection only, and may carry outbox events, which Postgres resends if Redis loses them.
- Time comes from an injected `Clock`; nothing calls `now()` directly, so tests move time instead of sleeping.
- Nights are local dates in the hotel's time zone; instants are UTC. The whole app runs in UTC.
- Entities are mapped to response records with MapStruct and never returned from controllers.
- Every error is an RFC 9457 problem detail with a stable `type` (e.g. `urn:roomkeeper:problem:sold-out`).

---

## 4. Data model

The central idea: **inventory is one row per room type per night, and the database itself refuses to oversell.**

| Table | Purpose and key points |
| --- | --- |
| `users` | Unique email, BCrypt hash, role (`GUEST`, `HOTEL_MANAGER`, `ADMIN`; admin can't be chosen at signup) |
| `hotels` | Owner, city, time zone, active flag, amenities, approval status and reviewer |
| `rooms` | A room *type*: base price, capacity, total count |
| `inventory` | Unique `(room_id, date)`; `total_count`, `booked_count`, `reserved_count`, `surge_factor`, `closed`, `total_overridden`, `version`. Check constraint `inventory_not_oversold`: booked + reserved ≤ total |
| `bookings` | Stay, rooms, status, **amount frozen at hold time**, `hold_expires_at`, `version` |
| `guests`, `booking_guests` | Saved guests a user reuses; soft-deleted so past bookings keep them |
| `payments` | Stripe session, status, amount, payment intent, refund id and amount. Partial unique index: at most one open or paid payment per booking |
| `processed_webhook_events` | Stripe event id as primary key, written in the same transaction as the change it makes |
| `outbox_events` | Type, JSON payload, `sent_at`, `published_at`, `attempts`, `last_error`, `failed_at` (parked after 10 failures) |
| `hotel_min_price` | Precomputed cheapest price per hotel per night, so search stays fast |
| `pricing_settings` | Fingerprint of the pricing configuration; a change re-prices every hotel at startup |
| `waitlist_entries` | Guests waiting for a sold-out stay, served oldest first |

**Migrations** (Flyway, `src/main/resources/db/migration`): V1 init · V2 users · V3 hotels, rooms, inventory · V4 hotel time zone · V5 inventory total override · V6 `hotel_min_price` · V7 admin role and approval · V8 bookings and guests · V9 guest soft delete · V10 payments and webhook events · V11 outbox · V12 refunds · V13 drop an unused index · V14 pricing settings · V15 inventory version (optimistic locking) · V16 outbox `sent_at` · V17 waitlist.

CI refuses any change to a migration already on `main` (`scripts/check-migrations.sh`), and `FlywayUpgradeIT` upgrades a populated older database to prove migrations work on real data, not just empty tables.

---

## 5. API surface

All routes sit under `/api/v1` except the webhook and health probes.

| Area | Endpoints | Who |
| --- | --- | --- |
| Auth | `POST /auth/signup`, `/auth/login`, `/auth/refresh`, `/auth/logout` | Anyone |
| Browse | `GET /hotels/search`, `GET /hotels/{id}/info` | Anyone |
| Profile | `GET`/`PATCH /users/profile`, `GET /users/bookings`, CRUD `/users/guests` | Signed in |
| Booking | `POST /bookings/init`, `/bookings/{id}/guests`, `/bookings/{id}/payments`, `/bookings/{id}/cancel`; `GET /bookings/{id}`, `/bookings/{id}/status` | Signed in |
| Waitlist | `POST`/`GET /waitlist`, `GET`/`DELETE /waitlist/{id}` | Signed in |
| Hotel admin | CRUD `/admin/hotels`, `PATCH .../activate`, `.../deactivate`; CRUD `/admin/hotels/{id}/rooms` | Hotel's manager |
| Inventory admin | `GET`/`PATCH /admin/inventory/rooms/{roomId}` over a date range | Hotel's manager |
| Reports | `GET /admin/hotels/{id}/bookings`, `GET /admin/hotels/{id}/reports` | Hotel's manager |
| Moderation | `GET /moderation/hotels`, `PATCH .../approve`, `.../reject` | Admin |
| Webhook | `POST /webhook/payment` | Stripe (signature, no JWT) |
| Health | `GET /livez`, `GET /readyz` | Public port |

Requests that create something (`init`, `payments`, `waitlist`) require an `Idempotency-Key` header. Access tokens last 15 minutes; refresh tokens last 7 days and are single use. The full contract is pinned by `OpenApiSnapshotIT` against `src/test/resources/openapi.json`, so any API change shows up as a reviewed diff.

---

## 6. Booking lifecycle

A booking moves through a strict state machine in domain code. Only a verified Stripe webhook can make it Confirmed.

```
                 add guests              start payment
   Reserved ───────────────▶ GuestsAdded ───────────────▶ PaymentPending ◀─┐ session ended
     │                          │                            │   │         │ unpaid, pay again
     │ hold timeout (10 min)    │ hold timeout               │   └─────────┘
     ▼                          ▼                            │
   Expired ◀─────────────────────────────────── hold timeout ┤
     │                                                       │ payment webhook
     │ late payment, rooms still free                        ▼
     └─────────────────────────────────────────────────▶ Confirmed ──cancel + refund──▶ Cancelled
```

1. **Init** locks the stay's inventory rows in date order, checks every night, increments `reserved_count`, freezes the price, and sets `hold_expires_at` 10 minutes out. Sold out is 409 `sold-out`.
2. **Add guests**, validated against room capacity, while the hold runs.
3. **Start payment** opens a Stripe Checkout session for the frozen amount. Stripe is called between two short transactions, never with the booking locked.
4. **Webhook**: verify the signature, then in one transaction record the event id, move counts from reserved to booked, confirm, and write an outbox event.
5. **Expiry**: a job every minute releases holds past their time, each in its own transaction, and closes any open Stripe session.
6. **Late payment**: a payment that lands after expiry re-checks the stay like a new booking. If the rooms are still free it confirms at the price paid; otherwise it refunds in full. Either way, never stuck.
7. **Cancel**: rooms go back on sale (or to the waitlist), the refund is made due under the policy (all back with 48 hours' notice before 2 PM hotel time on check-in, half with less, none once the stay has begun), and the refund and email go through the outbox.

---

## 7. The four hard problems

### 7.1 Selling the last room twice

- **Chosen:** pessimistic row locks (`SELECT … FOR UPDATE`, one row per night) taken in date order by *every* writer, so overlapping writes queue instead of deadlocking. A check constraint refuses an oversell even from raw SQL.
- **Rejected:** optimistic locking (conflicts cluster on the last rooms, exactly where retries are worst; later benchmarked, see §14) and Redis locks (a lock lost in failover lets two guests through).
- **Proved by:** `LastRoomConcurrencyIT` (50 guests, last room, exactly one wins), `BookingRacesIT` (bookings racing admin edits), `InventoryConstraintsIT`, and the load test's 50-guests-for-5-rooms race.

### 7.2 Charging or refunding twice

- **Chosen:** `Idempotency-Key` stored in Redis (`SET NX`, 24 h) with the original response replayed (`Idempotent-Replayed: true`), failing **closed** (503) if Redis is down. Webhook event ids are deduped in Postgres in the same transaction as the change. Every Stripe call that moves money carries its own idempotency key.
- **Rejected:** webhook dedupe in Redis (the mark would commit separately from the change); relying on the client to disable the button.
- **Proved by:** `InitIdempotencyIT`, `PaymentStartIT`, `PaymentWebhookIT` (two deliveries in flight confirm once), `CancellationIT` (refund made once).

### 7.3 Holds that never release

- **Chosen:** the hold lives in Postgres with an expiry time, reads show `EXPIRED` immediately, and a job (run by whichever instance holds the Redis lease `lock:hold-expiry`) gives the rooms back. Late payments are confirmed or refunded.
- **Rejected:** Redis key expiry notifications (fire-and-forget, lost on restart); releasing lazily on read (nobody reads an abandoned hold).
- **Proved by:** `HoldExpiryIT` (clock moved, not waited on), `HoldReleaseIT`, `HoldExpiryLockIT`, `LateWebhookIT`, `WaitlistIT`. After the load test, one job run released 152,425 abandoned holds.

### 7.4 Side effects lost or sent twice

- **Chosen:** a transactional outbox. Side effects are rows written in the same transaction as the change (the writer refuses to run outside one). A relay sends them into per-consumer Redis Streams (`outbox:booking-emails`, `outbox:account-emails`, `outbox:refunds`); readers in consumer groups lock the row with `SKIP LOCKED`, act, mark it published, commit, and only then acknowledge. Unacknowledged entries are claimed after 30 s; Postgres resends anything sent but unpublished after 2 minutes, so even a `FLUSHALL` only delays a side effect. Consumers tolerate repeats (email idempotency key = event id). An event failing 10 times is parked.
- **Rejected:** after-commit listeners alone (lost on crash); treating "in the stream" as delivered; Kafka (another service for three consumers); retrying forever.
- **Proved by:** `OutboxWriterIT`, `OutboxStreamIT`, `OutboxStreamLiveIT`, `CancellationIT`.

---

## 8. Redis: what it does and doesn't do

| Use | Key pattern | If Redis is down |
| --- | --- | --- |
| Rate limits (token bucket in Lua) | `rl:{route}:{key}` | Fail **open** (logged) |
| Idempotency keys | `idem:{userId}:{key}` | Fail **closed**: 503 |
| Search cache (60 s, per-city version) | `search:{shape}:…` | Fail open: read Postgres |
| Hotel info cache (10 min, per-hotel version) | `hotel:{shape}:{id}:v{n}` | Fail open |
| Job leases | `lock:hold-expiry`, `lock:inventory-roll`, … | Jobs skip a run |
| Refresh tokens (hashed, rotated, families) | `refresh:…`, `refresh-family:{id}` | Refresh asks the user to log in again |
| Outbox streams | `outbox:*` | Postgres poll and resend take over |

Redis runs with `maxmemory 256mb` and `volatile-ttl`, so short-lived caches and rate buckets are evicted before refresh tokens and idempotency keys (`RedisEvictionIT`). Cache key prefixes carry a hash of the cached record's shape (`CacheShapes`), so a deploy that changes a response never reads old entries with missing fields.

---

## 9. Pricing and search

- **Pricing** is a rule chain applied per night: base price → surge factor → +20% once a room type is 80% booked or held → +15% on Friday and Saturday nights → +25% on configured holidays. The price is frozen on the booking at hold time.
- **Search** returns hotels with a room type free for every night of the stay (`GROUP BY … HAVING COUNT(*) = nights`), cheapest first, in one query using `count(*) over ()` for pagination. Closed nights and inactive hotels are excluded.
- **Cheapest prices** live in `hotel_min_price`, recomputed after a booking commits on a small bounded executor, with at most one recompute waiting per hotel (`PendingRecomputes`), a fix found by the load test.
- **Pricing changes on deploy**: `pricing_settings` stores a fingerprint of the configuration plus `RULES_VERSION`; on startup, a mismatch re-prices every hotel in the background.
- **Time zones**: tested on UTC+14 and UTC−11 hotels, DST change days, a leap day, and holidays spanning the year boundary (`TimeZoneEdgesIT`).

---

## 10. Security

**Authentication**
- Stateless HS256 JWT access tokens (15 min), validated by Spring's resource server. Edge cases tested: expired, wrong issuer or key, `alg: none`, HS512, a tampered role claim (`JwtDecoderEdgeCasesTest`).
- Opaque refresh tokens stored as hashes in Redis, single use, organised in families: replaying a used token ends the whole session (theft detection).
- Passwords: BCrypt, at least 15 characters (NIST guidance for single-factor), at most 72 bytes.
- Signup always answers 202 with the same message, so it can't reveal registered emails; the owner of an existing account is emailed instead.

**Authorization**
- Roles `GUEST`, `HOTEL_MANAGER`, `ADMIN`. Managers see only their own hotels (403 otherwise). Hotels need admin approval before going on sale; editing a hotel's name or city sends it back for review.
- `AdminAuthorizationMatrixIT` runs 19 admin endpoints × 4 caller types (75 cases) and fails if a new admin endpoint isn't added to it.

**Abuse protection**
- Per-IP rate limits: login 10/min, signup 20/h, refresh 30/min, search 300/min; plus 5 failed logins per account per 15 minutes; at most 3 unpaid holds and 20 holds a minute per guest.
- The client IP comes from `X-Forwarded-For` only when the request comes from a proxy in `TRUSTED_PROXIES` (none by default).
- Request body limits (64 KB, 1 MB for the webhook); no control characters in names.

**Hardening**
- Actuator only on private port 8081; `/actuator/*` on 8080 is 404.
- `prod` refuses the development JWT secret and requires a Redis password; Swagger is off in `prod` unless `API_DOCS_ENABLED=true`.
- Security headers (CSP, Referrer-Policy, Permissions-Policy); a `roomkeeper_security_events_total` metric with WARN logs.
- Secrets only from a gitignored `.env` (`scripts/init-env.sh` generates them); Postgres and Redis ports bound to localhost.
- A full security audit on 2026-11-01 led to 11 fixes, merged with tests.

---

## 11. Resilience

Every wait on a store is bounded, so an outage fails fast instead of exhausting threads:

| Wait | Driver default | RoomKeeper |
| --- | --- | --- |
| Redis command | 60 s | 1 s |
| Free DB connection | 30 s | 3 s |
| DB read (`socketTimeout`) | forever | 5 s |

A lost or busy database answers 503 with `Retry-After`. `OutageIT` pauses the real containers (harsher than refusing connections, like a network partition) and checks:

- **Redis paused:** login, search, hotel info, and readiness work; refresh and booking get 503.
- **Postgres paused:** 503s and readiness down.
- **Pool exhausted:** 503.
- **Connections cut:** replaced, and requests succeed.

The readiness probe (`/readyz`) checks Postgres, not Redis, because the app works without Redis.

---

## 12. Monitoring and observability

**Metrics** are Micrometer meters, scraped by Prometheus from `/actuator/prometheus` on the private port 8081. Counts made inside a transaction are added only after commit, so rollbacks don't count.

| Metric | Meaning |
| --- | --- |
| `roomkeeper.bookings.initiated` | New holds (idempotent replays excluded) |
| `roomkeeper.holds.expired` | Holds released unpaid |
| `roomkeeper.webhooks.duplicates.ignored` | Stripe redeliveries ignored |
| `roomkeeper.repricing.dropped` | Recomputes dropped by a full queue (should stay 0) |
| `roomkeeper.rate.limit.rejections{route}` | 429s by route: login, signup, refresh, search |
| `roomkeeper.security.events` | Security-relevant events (failed logins, lockouts, …) |
| `roomkeeper.outbox.sent` / `.published` / `.claimed` / `.resent` | Outbox flow; claimed and resent stay near 0 when healthy |
| `roomkeeper.outbox.stream.pending` / `.stream.length{consumer}` | Per-stream backlog gauges |
| `cache.gets{cache,result}` | Cache hit and miss counts; hit ratio = hits / gets |

Plus Spring's HTTP latency histograms (for p50/p95/p99), JVM, and Hikari pool metrics.

**Stack.** `docker compose --profile metrics up` adds Prometheus (5 s scrape) and Grafana (localhost only, anonymous viewers). The dashboard is provisioned from `monitoring/grafana/dashboards/roomkeeper.json`, so it lives in git, not in Grafana's UI.

**Dashboard panels:** bookings initiated, holds expired, duplicate webhooks ignored, rate-limit rejections, and search cache hit ratio (stat tiles over the time range); then bookings per second, booking request latency (p50/p95/p99), responses per second by outcome, rate-limit rejections per second, cache hit ratio, database connections (in use and waiting), outbox events per second, and outbox stream backlog.

**Checked automatically.** `scripts/check-metrics.sh` confirms Prometheus scrapes the app and every dashboard query returns data.

**Health.** `/livez` (process up) and `/readyz` (Postgres reachable) on the public port; the Docker healthcheck and Render's deploy gate use `/readyz`.

**Logs.** Security logs name the client IP (`Failed login for … from …`); outbox failures record `last_error` on the row.

![The RoomKeeper Grafana dashboard during the load test](images/grafana-load-test.jpg)

---

## 13. Testing

**TDD throughout.** Each task started with a failing test. The design doc's eight signature tests (such as the 50-guest last-room race and the duplicate webhook) were committed red on their own (`test: …`) before the code that made them pass, so the history shows it.

| Layer | Tooling | Runs |
| --- | --- | --- |
| Unit (`*Test`, 54 classes) | JUnit 5, AssertJ, Mockito | `./mvnw test` (Surefire), no Docker |
| Integration (`*IT`, 81 classes) | Testcontainers (one shared Postgres and Redis), REST Assured against the real HTTP server | `./mvnw verify` (Failsafe) |
| Concurrency (`@RaceTest`, 12 tests) | Real threads, no `@Transactional` | Every build, plus 15 rounds nightly |
| Coverage | JaCoCo | Build fails below 94% lines / 83% branches, or below 100% on domain classes |
| Mutation | PIT on domain classes | Build fails below 100% test strength or 92% score (currently 93%) |
| API contract | `OpenApiSnapshotIT` | Any API change fails until the snapshot is updated |
| Smoke | `scripts/smoke.sh` | Against the running Compose stack, in CI |

**Notable test themes**
- Time is controlled through a `MutableClock`, reset before every test automatically (`MutableClockReset`); no `Thread.sleep` waits on business time.
- Outages (`OutageIT`), JWT edge cases, the authorization matrix, time-zone edges, Flyway upgrades from populated databases, and a cache race reproduced with a spy (`HotelInfoCacheRaceIT`).
- Flaky cache tests were traced to Lettuce's asynchronous writes and fixed by waiting for the entry (`awaitCached`), reproduced with Redis `CLIENT PAUSE`.

---

## 14. Performance and benchmarks

All numbers come from one laptop running the whole stack in Docker. Details are in the linked docs.

| What | Result |
| --- | --- |
| Search over 1,000 hotels, 1.1 M inventory rows | ~1 ms (city index plus `(room_id, date)` unique index) · [query-plans.md](query-plans.md) |
| Hotel report over 366 nights | ~13 ms (down from 25 ms after joining bookings once) |
| k6 booking load test | Up to ~1,800 req/s, booking p95 7 ms, no failures; DB pool (10) the first limit; exactly 5 of 50 racers win the last 5 rooms every run · [load-test.md](load-test.md) |
| Bug found by load | Repricing dropped 51,501 recomputes a minute → fixed with one waiting recompute per hotel; rerun dropped 0 |
| Pessimistic vs optimistic locking | Under contention, pessimistic made 2.2–2.4× more holds with no failures; optimistic gave up 54% after 5 attempts. Pessimistic stays the default · [locking-benchmark.md](locking-benchmark.md) |
| Platform vs virtual threads | Virtual threads served 14–19% more cached reads (21,300/s on 51 threads vs ~248), but DB-bound holds were 8–24% slower. Platform threads stay the default; `VIRTUAL_THREADS=true` switches · [virtual-threads-benchmark.md](virtual-threads-benchmark.md) |
| Hold expiry after load | 152,425 abandoned holds released in one run, at 200–480/s |

---

## 15. CI/CD and supply chain

**`ci.yml`** runs on every push to `main` and every pull request:

1. Refuse changes to migrations already on `main`.
2. Unit tests → PIT mutation tests → integration tests with the coverage floor (reports uploaded as artifacts).
3. Build the Docker image, run `init-env.sh`, start Compose, and run the smoke test.
4. Scan the image with Grype; a high or critical vulnerability with a fix available fails the build (`.grype.yaml` lists accepted ones with reasons).
5. On green `main`: publish `ghcr.io/gauravgondane26/roomkeeper:<sha>` with an SBOM and SLSA provenance (`mode=max`) as attestations.

**`codeql.yml`** scans the Java code and the workflows (`security-extended`) on push, pull request, and weekly.

**`nightly-races.yml`** repeats every `@RaceTest` 15 rounds at 02:30 UTC, runs all rounds even after a failure, and keeps failed rounds' reports.

**Guard rails**
- Actions are pinned to commit SHAs; `persist-credentials: false`.
- Runs on `main` are never cancelled by a newer push.
- Branch protection: pull requests into `main` need the `build` check; force pushes and deleting `main` are refused.
- Secret scanning with push protection; gitleaks was run over the full history before the repo went public.
- Dependabot opens weekly grouped updates for Maven, Actions, the Dockerfile, and Compose images (no automatic major bumps for Java, Postgres, or Redis).

---

## 16. Deployment

**Local:** `docker compose` runs the app (prod profile), Postgres 18, and Redis 8, with optional profiles: `metrics` (Prometheus and Grafana), `stripe` (Stripe CLI forwarding webhooks), `loadtest` (k6), and `scan` (Grype).

**Live (free tiers):** described by the `render.yaml` Blueprint ([deploy.md](deploy.md)).

| Piece | Where | Notes |
| --- | --- | --- |
| App | Render free web service (Docker, Singapore) | 512 MB / 0.1 CPU; JVM sized with `JAVA_TOOL_OPTIONS`, 40 Tomcat threads; sleeps after 15 min idle |
| Redis | Render Key Value (free) | Internal auth on, no external access, `volatile-ttl`; not persisted (users log in again after a restart; the outbox recovers from Postgres) |
| Postgres | Neon free plan (Singapore) | Direct endpoint, not the pooler, so Flyway doesn't run through PgBouncer; scales to zero |
| Secrets | Render-generated `JWT_SECRET` and `ADMIN_PASSWORD`; DB and Redis URLs entered at apply time | Never in the repo |
| Deploys | `autoDeployTrigger: checksPass` | A push to `main` deploys only once CI is green; `/readyz` gates traffic |

The live service serves Swagger UI at `/`. The first live deploy showed every client as `::1` because Render's proxy connects over loopback; `TRUSTED_PROXIES` now includes loopback so rate limits see real client IPs. Payments are off live until Stripe test keys and a webhook endpoint are added (steps in `deploy.md`).

---

## 17. Work done: timeline

The build followed an 8-week plan ([roadmap.md](roadmap.md)), each task one commit with its tests.

| Phase | Delivered |
| --- | --- |
| **Week 1: Skeleton** | Spring Boot project on Java 25, Compose with Postgres and Redis, profiles, Flyway, shared Testcontainers, `Clock` bean, REST Assured, multi-stage Dockerfile, smoke script, CI |
| **Week 2: Auth** | Users table, RFC 9457 errors, signup and login with BCrypt and JWT, security config, refresh tokens in Redis, logout, Lua token-bucket rate limiter, profile, Swagger with bearer auth |
| **Week 3: Hotels and inventory** | Hotels, rooms, inventory with check constraints, MapStruct, hotel and room CRUD with ownership, activation (365 nights), inventory admin over ranges, hotel time zones, hand-set totals |
| **Week 4: Pricing, search, caching** | Pricing rule chain, `hotel_min_price`, availability query, search and hotel info, `EXPLAIN ANALYZE`, Redis caches with eviction |
| **Review fixes** | 72-byte password bug, concurrent min-price upsert, version-keyed search cache, admin role and hotel approval, signup and refresh rate limits |
| **Week 5: Booking and holds** | Bookings, guests, state machine, locked init, the 50-thread test, hold expiry job with Redis lease, inventory roll job, deactivation, booking races, after-commit repricing |
| **CI hardening** | PR runs, migration guard, Dependabot, SHA-pinned actions, coverage floor, flaky cache test fix |
| **Week 6: Payments** | Payments and webhook tables, idempotency keys, Stripe client and fake, checkout sessions, signed webhooks with dedupe, late-payment handling, failed and expired sessions, manual Stripe CLI test |
| **Week 7: Lifecycle** | Outbox, cancellation policy, cancel with refunds through the outbox, hotel bookings and revenue reports, index cleanup, enumeration-proof signup |
| **Week 8: Hardening** | Business metrics, Prometheus and Grafana, Actuator lockdown, k6 load test, repricing fix, 100% domain coverage, README, prod secret checks, search rate limit and Redis eviction, trusted proxies, refresh-token families, CodeQL, branch protection, Grype and GHCR with SBOM, nightly races, re-pricing on config change, single-query search, cache shape versions, auth matrix, JWT edges, outage tests, time-zone edges, Flyway upgrade test, OpenAPI snapshot, paged moderation |
| **Stretch goals** | Pessimistic vs optimistic benchmark, PIT mutation testing, outbox over Redis Streams, waitlist, virtual-threads benchmark |
| **After the plan** | Two cleanup passes (dead code and duplication), a full security audit with 11 fixes, and the Render and Neon deploy with its follow-up fixes (Redis URL with password, outbox reader retrying Redis at startup, trusting Render's loopback proxy) |

---

## 18. Development workflow

- **TDD with a visible history:** failing test first; signature tests committed red on their own.
- **One commit per finished task** with its tests, code, config, and roadmap tick; Conventional Commit types with a descriptive subject and a body.
- **`./mvnw verify` before calling anything done** (needs Docker), plus REST Assured flows, the Compose smoke test, and a Swagger check.
- **Decisions are written down:** each roadmap item records what was decided and why, and the README pairs every decision with the test that proves it.
- Built with Claude Code, guided by `CLAUDE.md` rules, with LeanToken for indexed code discovery.

---

## 19. Known limitations and open items

| Item | Status |
| --- | --- |
| Password change, reset, and email verification | Not built; needs a real email sender (emails are a fake that logs) |
| Real email delivery | The outbox consumers are ready; the sender is a fake |
| Payments on the live deploy | Off until Stripe test keys and a webhook endpoint are set |
| Dependabot security alerts | To be enabled in GitHub settings (owner's action) |
| Emails appear in some logs | Low-severity audit finding, open |
| Free-tier behaviour | The app sleeps after 15 min (cold start ~3 min); scheduled jobs pause while it sleeps; Redis isn't persisted |
| Event ordering | A retry, claim, or resend can reorder a guest's emails after a failure (accepted) |
| Deactivating a hotel | Honours existing bookings; there's no "close for good and refund all" action |
| Roadmap checkbox "deploy to a free tier" | Deployed, but the box in `roadmap.md` isn't ticked yet |

---

## 20. Running it locally

Requires JDK 25 and Docker.

```bash
scripts/init-env.sh                          # once: .env with random secrets
docker compose up -d --build --wait          # app + Postgres 18 + Redis 8
scripts/smoke.sh                             # smoke checks
open http://localhost:8080                   # Swagger UI

docker compose --profile metrics up -d --build --wait   # + Prometheus :9090, Grafana :3000
docker compose --profile loadtest run --rm k6           # load test
docker compose --profile stripe up -d --wait            # Stripe CLI for test payments

./mvnw test       # unit tests
./mvnw verify     # unit + integration tests, coverage floor
./mvnw test-compile org.pitest:pitest-maven:mutationCoverage   # mutation tests
```

Quick API tour: sign up and log in → **Authorize** in Swagger → as a manager create a hotel and rooms → as `admin@roomkeeper.local` approve it → activate → as a guest search, `POST /bookings/init` with an `Idempotency-Key`, add guests, pay with card `4242 4242 4242 4242`.

---

## 21. Further reading

| Doc | Contents |
| --- | --- |
| [README](../README.md) | The hard problems, smaller decisions table, API usage, metrics, tests |
| [Project design](Hotel%20Booking%20Backend%20Project%20Design.md) | Goals, schema, API, state machine, Redis, build plan |
| [Roadmap](roadmap.md) | Every task, with what was decided |
| [Outbox streams](outbox-streams.md) | Outbox over Redis Streams with Postgres as backstop |
| [Query plans](query-plans.md) | `EXPLAIN ANALYZE` for search and reports |
| [Load test](load-test.md) | k6 runs and what the dashboard showed |
| [Locking benchmark](locking-benchmark.md) | Pessimistic vs optimistic |
| [Virtual threads benchmark](virtual-threads-benchmark.md) | Platform vs virtual threads |
| [Deploying](deploy.md) | Render and Neon free-tier setup |
