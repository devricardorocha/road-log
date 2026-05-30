# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

RoadLog is a Java 21 / Spring Boot 3 backend REST API for planning, logging, and sharing road trips. It is currently in **Phase 1–2** (monolith), with a roadmap toward Kubernetes, AWS, and microservices in later phases.

## Commands

```bash
# Start the full local stack (app + PostgreSQL + pgAdmin + Prometheus)
docker compose up --build

# Run all tests (unit + integration)
./mvnw verify

# Run only unit tests (no Spring context, fast)
./mvnw test

# Run mutation tests (PITest)
./mvnw test-compile org.pitest:pitest-maven:mutationCoverage
```

Coverage reports are generated at `target/site/jacoco` after `./mvnw verify`.

## Architecture

### Package structure

```
src/main/java/com/roadlog/
├── auth/       # JWT filter, token service, /v1/auth endpoints
├── trip/       # Trip + Waypoint entities, service, and controllers
├── expense/    # Expense + FuelStop entities, analytics queries
├── user/       # User account and profile
└── config/     # Spring Security, OpenAPI, and app-wide configuration
```

All domain logic lives inside vertical slices (`trip/`, `expense/`, etc.) — no global `service/` or `repository/` layer.

### Auth

JWT-based (JJWT, HS256) with refresh token rotation. The JWT filter lives in `auth/` and is wired through the security config in `config/`. Access token TTL and refresh TTL are driven by `JWT_EXPIRY_MS` / `JWT_REFRESH_EXPIRY_MS` env vars.

### Database

PostgreSQL 16 with Flyway versioned migrations under `src/main/resources/db/migration/`. No H2 in tests — integration tests spin up a real PostgreSQL container via Testcontainers. `Waypoint` has a JSONB column for flexible metadata (tags, photos, opening hours).

### Pagination

Trips list uses **cursor-based pagination** (not offset). See ADR-002 in the codebase for the rationale.

### Testing layers

| Layer | Approach |
|---|---|
| Unit | JUnit 5 + Mockito, no Spring context loaded |
| Integration | `@SpringBootTest` + Testcontainers (real PostgreSQL) |
| Controller | MockMvc + `@WebMvcTest` |
| External APIs | WireMock stubs (geocoding service) |
| Contracts | Pact consumer-driven contracts |

Tests live in `src/test/unit/`, `src/test/integration/`, and `src/test/contract/` — not the default Maven layout.

### Observability

Micrometer + Prometheus metrics exposed at `/actuator/prometheus`. Liveness and readiness probes at `/actuator/health/liveness` and `/actuator/health/readiness`.

## Environment variables

Copy `.env.example` to `.env` before running outside Docker Compose.

| Variable | Purpose |
|---|---|
| `DB_URL` | PostgreSQL JDBC URL |
| `DB_USERNAME` / `DB_PASSWORD` | Database credentials |
| `JWT_SECRET` | HS256 signing key (≥ 32 chars) |
| `JWT_EXPIRY_MS` / `JWT_REFRESH_EXPIRY_MS` | Token TTLs |
| `GEOCODING_API_KEY` | External geocoding service key |
