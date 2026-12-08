# Screening Transparency and Human Review in Recruitment Systems

Full stack candidate screening and hiring pipeline built with **Java 21, Spring Boot, Spring Data JPA, Flyway, and MySQL 8.4**.

[Case Study](https://ivyhongzhan.github.io/research/recruitment-system/) · [Browser Pipeline Demo](https://ivyhongzhan.github.io/assets/recruitment-demo.html) · [Recruitment Lens Analytics](https://ivyhongzhan.github.io/assets/recruitment-lens.html)

## Background

During my undergraduate research at Wuchang University of Technology (2020 to 2021), I designed a candidate review interface showing explicit screening criteria and missing field cues beside application records, ran usability sessions with eight participants talking through their review decisions, and implemented the workflow in Spring Boot and MySQL.

In 2026, I rebuilt the full stack application from scratch in Java 21, Spring Boot 3.5, Spring Data JPA, Flyway, and MySQL 8.4 with automated integration tests.

## Quick start

Requires Docker Desktop with Compose.

```sh
docker compose up --build
```

Open <http://localhost:8000>.

| Action | Command |
|---|---|
| Reset database volume | `docker compose down -v` |
| Start with an empty database | `RMS_SEED_DEMO=false docker compose up --build` |

## REST API and workflow rules

Spring Boot serves the browser interface and REST endpoints from the same origin:

| Area | Endpoints |
|---|---|
| Health & counts | `GET /api/health`, `GET /api/metrics` |
| Job openings | `GET/POST /api/jobs`, `PATCH /api/jobs/{id}/status` |
| Applications | `GET/POST /api/applications`, `GET /api/applications/{id}`, `PATCH /api/applications/{id}/stage` |
| Event log | `GET /api/audit?limit=40` |

Applications move through six stages:

```text
applied -> screening -> interview -> offer -> hired (plus rejected from any active stage)
```

- Stage updates check `expected_version` alongside JPA `@Version` optimistic locking and return `HTTP 409` on concurrent edits or invalid jumps.
- Candidate emails are normalized without case sensitivity, allowing one application per candidate and job opening.
- Closing a job opening stops new applications while keeping active applications in the pipeline.
- Every state change and its event log entry commit together in a single database transaction.

## Integration tests

Requires Java 21, Maven 3.9+, and Docker (Testcontainers locally, or a MySQL 8.4 service container in GitHub Actions):

```sh
mvn verify
```

`RecruitmentApiIntegrationTest` verifies schema migration, job creation and closing, six stage transitions, optimistic version conflict handling, duplicate prevention, literal wildcard search, and event persistence across server restarts.

## Repository structure

- `src/main/java`: Spring Boot controllers, services, JPA entities, repositories, and sample data seeder
- `src/main/resources/db/migration`: Flyway SQL schema migrations
- `src/main/resources/static`: Browser workspace UI
- `src/test/java`: MySQL 8.4 integration test suite
- `analytics-lens/`: Companion descriptive analytics view over 360 sample application timelines (`node --test analytics-lens/web/core.test.mjs`)
- `docs/`: [Architecture notes](docs/ARCHITECTURE.md) and [usability session protocol](docs/FORMATIVE_EVALUATION.md)
- `legacy-fastapi/`: Earlier Python FastAPI and SQLite baseline
