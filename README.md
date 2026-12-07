
***

# Recruitment Management System

A recruitment tracking system covering job posting, application tracking, and candidate management. Built with Java 21, Spring Boot, Spring Data JPA, and MySQL 8.4.




## Run

Requires Docker Desktop with Compose.

```sh
docker compose up --build
```

Open <http://localhost:8000>.

| Task | Command |
|---|---|
| Reset the database | `docker compose down -v`, then start again |
| Start without seed data | `RMS_SEED_DEMO=false docker compose up --build` |

MySQL data is stored in a named volume and survives restarts. Set `MYSQL_PASSWORD` and `MYSQL_ROOT_PASSWORD` for any use beyond the local demo.

## API

Spring Boot serves the frontend and the REST API from the same origin. Routes and JSON fields match the earlier FastAPI version.

| Area | Routes |
|---|---|
| Health and descriptive metrics | `GET /api/health`, `GET /api/metrics` |
| Jobs | `GET/POST /api/jobs`, `PATCH /api/jobs/{id}/status` |
| Applications | `GET/POST /api/applications`, `GET /api/applications/{id}`, `PATCH /api/applications/{id}/stage` |
| Audit | `GET /api/audit?limit=40` |

Filters: `search`, `job_id`, `stage`.

```text
applied → screening → interview → offer → hired
```

- `rejected` is reachable from every active stage. `hired` and `rejected` are terminal.
- Stage updates require `expected_version`. Stale versions and invalid transitions return HTTP 409.
- Emails are normalized case-insensitively.
- A candidate can apply to multiple jobs, with one application per job.
- Closed jobs reject new applications and keep existing ones.
- Each accepted change commits with its operation event in one transaction.

## Workflow design

| Rule | Reason | Out of scope |
|---|---|---|
| Linear stages, no skipping or backward moves | Every change is explicit and the next action is visible | Fast-track hiring, corrections, parallel stages |
| Rejection from any active stage; Hired and Rejected are terminal | Final outcomes stay fixed | Candidate withdrawal, declined offers, reopening |
| One application per candidate email and job | Prevents duplicates | Reapplication, separate recruitment cycles |
| Single Interview stage | Keeps the overview compact | Multiple rounds, scheduling |
| Closed jobs reject new applications; existing ones remain | Separates intake from work in progress | Auto-cancelling active applications |
| Updates require the current version | Detects stale edits | Conflict merging, multi-user approval |

These rules are my design decisions and have not been validated with recruiters. Withdrawal and declined offers need their own outcome states, separate from employer rejection.

## Architecture

```text
Existing browser UI (HTML / CSS / JS)
               │ same-origin REST
               ▼
Spring Boot REST controllers ── services/repositories (Spring Data JPA)
               │
               ├── Flyway versioned schema migration
               └── MySQL 8.4 (jobs, candidates, applications, audit_events)
```

Database constraints enforce stage and status domains, unique normalized email, foreign keys, and one application per candidate and job. JPA optimistic locking backs the application version. Migrations are in `src/main/resources/db/migration/`.

## Tests

Requires Java 21, Maven 3.9+, and Docker for Testcontainers.

```sh
mvn verify
```

`RecruitmentApiIntegrationTest` runs against MySQL 8.4, using Testcontainers locally and a MySQL service container on GitHub Actions.

[Run 42068376340](https://github.com/ivyhongzhan/recruitment-management-system/actions/runs/42068376340): **5 tests, 0 failures, 0 errors, 0 skipped**.

Coverage:

- Seeded data, job and application creation
- All six stages, rejection, valid and invalid transitions
- Optimistic version conflicts
- Duplicate prevention and case-insensitive candidate handling
- Literal wildcard search
- Closed and reopened jobs
- Validation, scoped histories, audit persistence
- Frontend and API serving over HTTP

A CI smoke test wrote a job, restarted Spring Boot, and read the same record back from MySQL. JavaScript syntax checks passed.

## FastAPI baseline

The FastAPI/SQLite version is in `legacy-fastapi/`, documented in `README_FASTAPI_BASELINE.md`. Its integration suite passed 15/15 under Python 3.14 before migration.

The browser UI carried over unchanged to `src/main/resources/static/`.

The online portfolio Demo is a static GitHub Pages build. It stores interactions in browser localStorage and runs independently of this MySQL database.

## Capstone background

For my 2021 BEng capstone I designed and implemented job posting, application tracking, and candidate management with Spring Boot and MySQL. I ran think-aloud usability testing with 8 participants and revised the interface from the findings.

The code here was rebuilt in 2026; the thesis source was not recovered. This version has engineering tests and no new participant study. Case studies are in `portfolio/`.

## Recruitment Lens (2026)

[Recruitment Lens](https://ivyhongzhan.github.io/Ivyhongzhan/assets/recruitment-lens.html) is a read-only browser demo that presents recruitment stage-reach fractions, subgroup denominators, and event histories. It uses 360 synthetic records.

It covers HCI interface choices, computational descriptive analysis, and information-systems provenance. Source and methodological limits are in [analytics-lens/README.md](analytics-lens/README.md).

The demo runs independently of the Java API and MySQL database. It makes no hiring decisions, and its synthetic data supports no empirical fairness finding.

## Evaluation

The [formative evaluation protocol](docs/FORMATIVE_EVALUATION.md) contains task prompts, observation criteria, consent and data-handling preparation, and blank recording templates. The study has not been conducted.

## Audit scope

`/api/audit` and `audit_events` store operation-event history: event and object identifiers, timestamps, and state changes.

The log records no operator identity or authorization, has no tamper-evident protection, and logs rejected requests only partially. Shared deployment requires authentication, role permissions, actor identity, and data-retention controls.

## Repository layout

- `src/main/java`: API, persistence entities, repositories, frontend routes, synthetic seed
- `src/main/resources/db/migration`: Flyway schema
- `src/main/resources/static`: recruitment UI
- `src/test/java`: MySQL Testcontainers integration tests
- `legacy-fastapi/`: FastAPI application and tests
- `portfolio/`: research case studies
- `docs/screenshots/`: screenshots from the earlier UX review
