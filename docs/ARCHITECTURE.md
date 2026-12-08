# Architecture Notes

## Stack overview

Spring Boot 3.5 on Java 21 serves the browser workspace and JSON REST endpoints from a single service, backed by MySQL 8.4:

`Browser UI -> Spring Boot REST Controllers -> Spring Data JPA -> MySQL 8.4`

- **Schema management:** Flyway migrations in `src/main/resources/db/migration/` define all tables (`jobs`, `candidates`, `applications`, `audit_events`), foreign keys, unique indexes, and stage check constraints. Hibernate runs in `validate` mode.
- **Concurrency and validation:** Stage transitions verify `expected_version` at the API boundary and enforce optimistic locking via JPA `@Version`. Updates and event history records commit in one transaction.
- **Parameterized queries:** Search filters bind user input through parameterized JPQL queries and treat `%` and `_` characters literally.
- **Earlier baseline:** `legacy-fastapi/` retains the initial Python FastAPI and SQLite prototype whose route contract and static frontend were carried over into the Java service.
