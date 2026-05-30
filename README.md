# 🗺️ RoadLog

> A backend platform for planning, logging, and sharing road trips.

Users create trips, add waypoints, log fuel stops and expenses, track routes, and get travel insights. Every architectural decision in this project has a story behind it — this is not a tutorial app, it is a system that grows with deliberate intent.

![Java](https://img.shields.io/badge/Java-21-brightgreen?style=flat-square)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-brightgreen?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?style=flat-square)
![Docker](https://img.shields.io/badge/Docker_Compose-ready-blue?style=flat-square)
![Phase](https://img.shields.io/badge/Phase-1_Monolith-orange?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

---

## Overview

RoadLog is a portfolio project built to practice real-world Java backend development. It starts as a JWT-secured REST API monolith and evolves — phase by phase — into a cloud-native, event-driven microservices platform on AWS.

The domain is intentional: road trips naturally exercise every layer of a backend system — geospatial queries, async expense processing, event-driven notifications, and multi-currency analytics — without any forced technical fits.

---

## Domain Entities

| Entity | Description |
|---|---|
| `User` | Account, profile, preferred currency |
| `Trip` | Name, start/end date, status (`PLANNED` / `IN_PROGRESS` / `COMPLETED`) |
| `Waypoint` | Location name, lat/lng coordinates, order in trip, notes |
| `FuelStop` | Waypoint reference, liters, price per liter, total cost |
| `Expense` | Category (food, accommodation, toll, fuel), amount, currency, date |

---

## Quick Start

```bash
# Clone the repository
git clone https://github.com/you/roadlog.git && cd roadlog

# Start the full local stack (app + PostgreSQL + pgAdmin)
docker compose up --build

# API is available at
http://localhost:8080/swagger-ui.html
```

> Requires Docker and Docker Compose. No other setup needed.

---

## Core Endpoints

### Authentication

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/auth/register` | Register a new user account |
| `POST` | `/v1/auth/login` | Authenticate, returns JWT access token |
| `POST` | `/v1/auth/refresh` | Refresh an expired access token |

### Trips

| Method | Path | Description |
|---|---|---|
| `GET` | `/v1/trips` | List trips (cursor-paginated, filterable by status/country) |
| `POST` | `/v1/trips` | Create a new trip |
| `GET` | `/v1/trips/{id}` | Get trip details with waypoints |
| `PATCH` | `/v1/trips/{id}` | Update trip status or details |
| `DELETE` | `/v1/trips/{id}` | Delete a trip (owner only) |

### Waypoints & Expenses

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/trips/{id}/waypoints` | Add a waypoint to a trip |
| `GET` | `/v1/trips/{id}/waypoints` | List waypoints ordered by sequence |
| `POST` | `/v1/trips/{id}/expenses` | Log an expense for a trip |
| `GET` | `/v1/trips/{id}/expenses` | List expenses aggregated by category |

### Infrastructure

| Method | Path | Description |
|---|---|---|
| `GET` | `/actuator/health/liveness` | Kubernetes liveness probe |
| `GET` | `/actuator/health/readiness` | Kubernetes readiness probe |
| `GET` | `/actuator/prometheus` | Prometheus metrics scrape endpoint |

Full spec available at `/swagger-ui.html` when running locally.

---

## Environment Variables

Copy `.env.example` to `.env` and fill in the values before running locally outside Docker Compose.

| Variable | Description |
|---|---|
| `DB_URL` | PostgreSQL JDBC connection string |
| `DB_USERNAME` | Database user |
| `DB_PASSWORD` | Database password |
| `JWT_SECRET` | HS256 signing key (minimum 32 characters) |
| `JWT_EXPIRY_MS` | Access token TTL in milliseconds |
| `JWT_REFRESH_EXPIRY_MS` | Refresh token TTL in milliseconds |
| `GEOCODING_API_KEY` | External geocoding service API key |

---

## Test Suite

```bash
# Run all tests
./mvnw verify

# Run only unit tests
./mvnw test

# Run mutation tests (PITest)
./mvnw test-compile org.pitest:pitest-maven:mutationCoverage
```

| Layer | Tool | Notes |
|---|---|---|
| Unit tests | JUnit 5 + Mockito | Arrange / Act / Assert, no Spring context |
| Integration tests | `@SpringBootTest` + Testcontainers | Real PostgreSQL container, no H2 shortcuts |
| Controller tests | MockMvc + `@WebMvcTest` | Isolated controller layer testing |
| External API stubs | WireMock | Geocoding API stubbed in all integration tests |
| Contract tests | Pact | Consumer-driven contracts for every endpoint |
| Mutation testing | PITest | Verifies tests actually catch bugs, not just run |
| Coverage | JaCoCo | Reports generated in `target/site/jacoco` |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3, Spring Security, Spring Data JPA |
| Database | PostgreSQL 16 with Flyway migrations |
| Auth | JWT via JJWT, refresh token rotation |
| API spec | OpenAPI 3.0 via springdoc-openapi |
| Testing | JUnit 5, Mockito, Testcontainers, WireMock, Pact, PITest, JaCoCo |
| Observability | Micrometer + Prometheus + Actuator |
| Local stack | Docker Compose (app + PostgreSQL + pgAdmin + Prometheus) |
| Build | Maven (multi-stage Docker build) |

---

## Project Structure

```
roadlog/
├── src/
│   ├── main/
│   │   ├── java/com/roadlog/
│   │   │   ├── auth/          # JWT filter, token service, auth endpoints
│   │   │   ├── trip/          # Trip, Waypoint entities and service layer
│   │   │   ├── expense/       # Expense, FuelStop entities and analytics
│   │   │   ├── user/          # User account and profile management
│   │   │   └── config/        # Security, OpenAPI, and app configuration
│   │   └── resources/
│   │       ├── db/migration/  # Flyway versioned SQL scripts
│   │       └── application.yml
│   └── test/
│       ├── unit/              # Pure unit tests, no Spring context
│       ├── integration/       # @SpringBootTest + Testcontainers
│       └── contract/          # Pact consumer contract definitions
├── docker-compose.yml
├── Dockerfile
└── pom.xml
```

---

## Notable SQL Queries

RoadLog exercises PostgreSQL beyond basic CRUD:

- **Total trip cost by category** — `GROUP BY` with `SUM` across expense categories
- **Haversine distance** — calculates distance between waypoints using coordinate math in SQL
- **Top 5 most expensive trips** — window function with `RANK() OVER (PARTITION BY user_id)`
- **Nearby waypoints** — finds all waypoints within 50km of a given coordinate
- **Expense timeline** — `LAG()` / `LEAD()` for day-over-day spending comparison

Indexes on `user_id`, `trip_id`, and `created_at`. JSONB column on `Waypoint` for flexible metadata (opening hours, photos, tags).

---

## Roadmap

| Phase | Status | Description |
|---|---|---|
| **Phase 1–2** | ✅ Current | Monolith REST API, JWT auth, full test suite, Docker Compose |
| **Phase 3** | ⬜ Planned | Kubernetes via Helm, Jenkins CI/CD, HPA autoscaling |
| **Phase 4** | ⬜ Planned | AWS (RDS, S3, Lambda, SQS), Prometheus, Grafana, OpenTelemetry |
| **Phase 5** | ⬜ Planned | Microservices split, Kafka event flow, Outbox pattern, Resilience4j |
| **Phase 6** | ⬜ Planned | OWASP audit, k6 load tests, mTLS, zero-downtime blue-green deploys |

See [`PROJECT.md`](./PROJECT.md) for the full architecture description of each phase.

---

## Architecture Decision Records

ADRs are committed to the repository as the project evolves. Each decision documents context, the option chosen, and the trade-offs accepted.

| ADR | Decision |
|---|---|
| ADR-001 | Why Kafka over RabbitMQ for trip lifecycle events *(Phase 5)* |
| ADR-002 | Why cursor-based pagination over offset |
| ADR-003 | Why Avro over JSON for Kafka messages *(Phase 5)* |
| ADR-004 | Why saga choreography over orchestration *(Phase 5)* |
| ADR-005 | Why Resilience4j circuit breaker on the expense-service call *(Phase 5)* |

---

## License

MIT — see [`LICENSE`](./LICENSE) for details.