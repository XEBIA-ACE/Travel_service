# AGENTS.md — TravelSearchService

> **Purpose:** Scaffold and implementation guide for the TravelSearchService — a polyglot service combining a Java/Spring Boot core backend with a Node.js/Express API gateway layer. This document is the authoritative reference for any AI coding agent working on this repository.

---

## 1. Stack

| Technology | Version (minimum) | Role |
|---|---|---|
| Java | 17 (LTS) | Core business logic, domain models, provider integration |
| Spring Boot | 3.2.x | REST controllers, dependency injection, configuration, scheduling |
| Spring WebFlux | (bundled with Boot) | Reactive HTTP client for external provider calls |
| Spring Data JPA | (bundled with Boot) | ORM for caching/persistence layer |
| Node.js | 20 LTS | API gateway / BFF (Backend-for-Frontend) layer |
| Express | 4.x | Routing, middleware, request aggregation |
| Axios | 1.x | HTTP client from Node.js gateway to Spring Boot services |
| PostgreSQL | 15 | Primary relational store (search result caching, audit logs) |
| Redis | 7 | Short-lived search result cache, rate-limit counters |
| Maven | 3.9.x | Java build tool |
| npm / pnpm | 10.x / 9.x | Node.js package management |
| JUnit 5 | (bundled with Boot) | Java unit & integration testing |
| Mockito | (bundled with Boot) | Java mocking framework |
| Jest | 29.x | Node.js unit & integration testing |
| Supertest | 6.x | Express HTTP endpoint testing |
| WireMock | 3.x | Stubbing external flight/hotel provider APIs in tests |
| Testcontainers | 1.19.x | Spin up PostgreSQL/Redis in integration tests |
| Docker / Compose | 24.x / 2.x | Containerisation and local orchestration |
| GitHub Actions | — | CI/CD pipeline |
| Checkstyle | 10.x | Java code style enforcement |
| ESLint + Prettier | 8.x / 3.x | Node.js code style enforcement |
| Jacoco | 0.8.x | Java code coverage reporting |

---

## 2. Project Structure

```
travel-search-service/
│
├── AGENTS.md                          # This file — agent scaffold guide
├── tasks.md                           # Agent-generated task checklist (created before coding)
├── README.md                          # Human-readable service overview
├── docker-compose.yml                 # Local dev orchestration (all services)
├── docker-compose.test.yml            # Integration test overrides
├── .env.example                       # Environment variable template (never commit .env)
├── .gitignore
│
├── gateway/                           # Node.js / Express API gateway (BFF layer)
│   ├── Dockerfile
│   ├── package.json
│   ├── pnpm-lock.yaml
│   ├── .eslintrc.json
│   ├── .prettierrc
│   ├── jest.config.js
│   ├── src/
│   │   ├── app.js                     # Express app factory (no listen call here)
│   │   ├── server.js                  # Entry point — binds port, starts server
│   │   ├── config/
│   │   │   ├── index.js               # Centralised config loaded from env vars
│   │   │   └── logger.js              # Winston/pino logger setup
│   │   ├── routes/
│   │   │   ├── index.js               # Mounts all route modules
│   │   │   ├── flights.routes.js      # GET /api/v1/flights/search
│   │   │   └── hotels.routes.js       # GET /api/v1/hotels/search
│   │   ├── controllers/
│   │   │   ├── flights.controller.js  # Validates input, calls service, returns response
│   │   │   └── hotels.controller.js
│   │   ├── services/
│   │   │   ├── flights.service.js     # Calls Spring Boot flight microservice via Axios
│   │   │   └── hotels.service.js      # Calls Spring Boot hotel microservice via Axios
│   │   ├── middleware/
│   │   │   ├── errorHandler.js        # Centralised Express error handler
│   │   │   ├── requestValidator.js    # Joi/Zod schema validation middleware
│   │   │   └── rateLimiter.js         # express-rate-limit backed by Redis
│   │   └── utils/
│   │       ├── httpClient.js          # Axios instance with interceptors & retry logic
│   │       └── responseMapper.js      # Normalises upstream responses to client schema
│   └── tests/
│       ├── unit/
│       │   ├── controllers/
│       │   │   ├── flights.controller.test.js
│       │   │   └── hotels.controller.test.js
│       │   ├── services/
│       │   │   ├── flights.service.test.js
│       │   │   └── hotels.service.test.js
│       │   └── utils/
│       │       └── responseMapper.test.js
│       └── integration/
│           ├── flights.routes.test.js # Supertest against real Express app
│           └── hotels.routes.test.js
│
├── core/                              # Spring Boot Java service (monorepo module)
│   ├── Dockerfile
│   ├── pom.xml                        # Maven project descriptor
│   ├── checkstyle.xml                 # Checkstyle rules
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   └── com/travelsearch/core/
│       │   │       ├── TravelSearchCoreApplication.java   # @SpringBootApplication entry
│       │   │       ├── config/
│       │   │       │   ├── WebClientConfig.java           # Spring WebFlux WebClient beans
│       │   │       │   ├── RedisConfig.java               # Lettuce/Redis connection factory
│       │   │       │   ├── CacheConfig.java               # Spring Cache + TTL settings
│       │   │       │   └── SecurityConfig.java            # Spring Security (API key auth)
│       │   │       ├── controller/
│       │   │       │   ├── FlightSearchController.java    # POST /internal/v1/flights/search
│       │   │       │   └── HotelSearchController.java     # POST /internal/v1/hotels/search
│       │   │       ├── service/
│       │   │       │   ├── FlightSearchService.java       # Orchestrates provider calls
│       │   │       │   ├── HotelSearchService.java
│       │   │       │   ├── FlightAggregatorService.java   # Merges, deduplicates, ranks results
│       │   │       │   └── HotelAggregatorService.java
│       │   │       ├── provider/
│       │   │       │   ├── FlightProviderClient.java      # Interface for flight data sources
│       │   │       │   ├── HotelProviderClient.java
│       │   │       │   ├── amadeus/
│       │   │       │   │   ├── AmadeusFlightClient.java   # Amadeus API integration
│       │   │       │   │   └── AmadeusResponseMapper.java
│       │   │       │   └── booking/
│       │   │       │       ├── BookingHotelClient.java    # Booking.com API integration
│       │   │       │       └── BookingResponseMapper.java
│       │   │       ├── model/
│       │   │       │   ├── domain/
│       │   │       │   │   ├── FlightSearchRequest.java
│       │   │       │   │   ├── FlightSearchResult.java
│       │   │       │   │   ├── HotelSearchRequest.java
│       │   │       │   │   └── HotelSearchResult.java
│       │   │       │   └── entity/
│       │   │       │       ├── SearchAuditLog.java        # JPA entity — audit every search
│       │   │       │       └── CachedSearchResult.java    # JPA entity — DB-level cache fallback
│       │   │       ├── repository/
│       │   │       │   ├── SearchAuditLogRepository.java
│       │   │       │   └── CachedSearchResultRepository.java
│       │   │       └── exception/
│       │   │           ├── ProviderUnavailableException.java
│       │   │           ├── SearchValidationException.java
│       │   │           └── GlobalExceptionHandler.java    # @RestControllerAdvice
│       │   └── resources/
│       │       ├── application.yml                        # Base config
│       │       ├── application-local.yml                  # Local dev overrides
│       │       ├── application-test.yml                   # Test profile
│       │       └── db/migration/                          # Flyway SQL migrations
│       │           ├── V1__create_audit_log.sql
│       │           └── V2__create_cached_results.sql
│       └── test/
│           └── java/
│               └── com/travelsearch/core/
│                   ├── controller/
│                   │   ├── FlightSearchControllerTest.java
│                   │   └── HotelSearchControllerTest.java
│                   ├── service/
│                   │   ├── FlightSearchServiceTest.java
│                   │   ├── HotelSearchServiceTest.java
│                   │   ├── FlightAggregatorServiceTest.java
│                   │   └── HotelAggregatorServiceTest.java
│                   ├── provider/
│                   │   ├── AmadeusFlightClientTest.java
│                   │   └── BookingHotelClientTest.java
│                   └── integration/
│                       ├── FlightSearchIntegrationTest.java
│                       └── HotelSearchIntegrationTest.java
│
└── infra/                             # Infrastructure-as-code and shared config
    ├── nginx/
    │   └── nginx.conf                 # Reverse proxy: routes /api → gateway:3000
    └── scripts/
        ├── seed-db.sh                 # Local DB seed script
        └── wait-for-it.sh            # Container startup dependency helper
```

---

## 3. Required Workflow

The agent **must** follow these steps in order. Do not skip or reorder.

### Step 1 — Read All Specifications
- Read every spec file present in the repository root or `docs/` directory before writing any code.
- Identify all functional requirements, data contracts, and external provider details.
- Note any ambiguities; add them as `⚠️ ASSUMPTION:` comments in `tasks.md`.

### Step 2 — Create `tasks.md`
- Create `tasks.md` in the repository root **before writing any implementation code**.
- Break work into numbered, atomic tasks grouped by layer: `[GATEWAY]`, `[CORE]`, `[INFRA]`, `[TEST]`.
- Each task must have a status field: `[ ] pending`, `[x] done`, `[~] in-progress`.
- Example format:
  ```markdown
  ## Tasks
  ### [CORE]
  - [ ] CORE-01: Scaffold Maven project with Spring Boot 3.2 parent POM
  - [ ] CORE-02: Implement FlightSearchService with provider fan-out logic
  ### [GATEWAY]
  - [ ] GW-01: Scaffold Express app with helmet, cors, morgan middleware
  ```

### Step 3 — Scaffold Infrastructure First
- Create `docker-compose.yml` with PostgreSQL, Redis, and placeholder service definitions.
- Create `.env.example` with all required environment variable keys (no real secrets).
- Create both `Dockerfile`s (gateway and core) before writing application code.
- Verify Docker builds succeed: `docker compose build`.

### Step 4 — Implement Core (Spring Boot) Layer
- Implement in this order: models → repositories → provider clients → services → controllers → exception handlers → config.
- Every class that has external dependencies must use constructor injection (no field injection).
- Run `mvn checkstyle:check` after each file; fix violations immediately.
- Do not proceed to the gateway layer until `mvn verify` passes with zero test failures.

### Step 5 — Implement Gateway (Node.js/Express) Layer
- Implement in this order: config → middleware → utils → services → controllers → routes → app.js → server.js.
- Run `pnpm lint` after each file; fix all ESLint errors before moving on.
- Do not start integration tests until all unit tests pass: `pnpm test --testPathPattern=unit`.

### Step 6 — Write and Run All Tests
- Write tests alongside implementation (not after all code is complete).
- Achieve **≥ 90% line and branch coverage** in both Java (Jacoco) and Node.js (Jest `--coverage`).
- Run the full test suite:
  ```bash
  # Java
  cd core && mvn verify -Ptest
  # Node.js
  cd gateway && pnpm test --coverage
  ```
- All tests must pass before proceeding to validation.

### Step 7 — Validate End-to-End
- Start the full stack: `docker compose up --build`.
- Execute smoke tests against the gateway:
  - `GET /health` → `200 OK`
  - `GET /api/v1/flights/search?origin=LHR&destination=JFK&date=2025-06-01` → `200` with result array
  - `GET /api/v1/hotels/search?city=NYC&checkIn=2025-06-01&checkOut=2025-06-05` → `200` with result array
- Confirm Redis caching: repeat identical request, verify `X-Cache: HIT` response header.
- Update all tasks in `tasks.md` to `[x] done`.

---

## 4. Coding Conventions

### Java / Spring Boot

- **Package structure:** `com.travelsearch.core.<layer>` — never mix layers in one package.
- **Naming:**
  - Classes: `PascalCase` — suffix by role: `*Controller`, `*Service`, `*Repository`, `*Client`, `*Mapper`, `*Config`, `*Exception`.
  - Methods: `camelCase`, verb-first: `searchFlights()`, `aggregateResults()`, `mapToDto()`.
  - Constants: `UPPER_SNAKE_CASE` in a dedicated `*Constants.java` class.
  - DTOs and domain models: immutable records or `@Value`-annotated Lombok classes.
- **Architecture patterns:**
  - Strict layering: Controller → Service → Provider Client. Controllers must never call repositories directly.
  - Use the **Strategy pattern** for provider clients — each provider implements `FlightProviderClient` or `HotelProviderClient` interface.
  - Use **Spring `@Cacheable`** on service methods with explicit `key` and `cacheNames`; never cache in controllers.
  - All external HTTP calls via `WebClient` (reactive); wrap with `.timeout()` and `.onErrorResume()`.
  - Use `@Validated` + JSR-380 annotations on all request models; throw `SearchValidationException` on failure.
- **Error handling:** All exceptions bubble to `GlobalExceptionHandler`; return RFC 7807 Problem Detail responses.
- **Logging:** SLF4J only — never use `System.out`. Log at `DEBUG` for provider requests/responses, `INFO` for search events, `ERROR` for provider failures.
- **Configuration:** All external values via `application.yml` bound with `@ConfigurationProperties`; no hardcoded URLs or secrets.

### Node.js / Express

- **Module system:** ESM (`"type": "module"` in `package.json`) with `.js` extensions on all imports.
- **Naming:**
  - Files: `kebab-case.js`
  - Functions/variables: `camel