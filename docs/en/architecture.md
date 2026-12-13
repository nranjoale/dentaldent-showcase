# Architecture and technical decisions

[← Back to the README](../../README.en.md) · [Español](../es/arquitectura.md)

This document explains **how DentalDent is built and why**. The code snippets are **simplified examples written for this showcase**, not code from the private repository.

## Overview

| Part | Technology | For whom |
|---|---|---|
| REST API | Java 25, Spring Boot 4, Spring Security, Spring Data JPA | All clients |
| Database | PostgreSQL 18 with versioned Flyway migrations | The API |
| Web | React 19, TypeScript, Vite | Staff and patients |
| Desktop | Electron, packaging the same web interface | Dentist, reception and assistant |
| Mobile app | Flutter for Android | Patients |
| Deployment | Docker Compose and Caddy as a reverse proxy with HTTPS | Operations |
| External services | Transactional email, WhatsApp Business Cloud API, Firebase Cloud Messaging | Reminders and notices |

## Decisions that taught me the most

### 1. One API for three clients, from the same origin

The web, desktop and mobile apps talk to the same API. The reverse proxy serves the web app and the API from **the same domain**, so the session travels in a secure cookie and there is no need to open CORS to other origins.

### 2. Packages by feature, layers inside each one

The API code is grouped by what it does (schedule, clinical, finances, patients, notifications…). Inside each package the flow is always **controller → service → repository**.

An **ArchUnit** test turns these rules into something that is checked automatically:

- a controller never uses the database directly;
- shared packages (configuration, utilities, audit) do not depend on business packages;
- there are no cycles between packages;
- **no endpoint is left without a role**: if someone adds an endpoint without `@PreAuthorize`, the test fails.

```java
// Simplified example of the idea
@ArchTest
static final ArchRule controllersWithoutDirectDataAccess =
        noClasses().that().haveSimpleNameEndingWith("Controller")
                   .should().dependOnClassesThat()
                   .haveFullyQualifiedName("org.springframework.jdbc.core.JdbcTemplate");
```

### 3. The database also protects the rules

Two confirmed appointments of the same dentist cannot overlap. Instead of trusting only the code, the rule lives in PostgreSQL as an **exclusion constraint** on time ranges:

```sql
-- Simplified example
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE cita ADD CONSTRAINT no_overlap_per_dentist
    EXCLUDE USING gist (odontologo_id WITH =, tsrange(inicio, fin) WITH &&)
    WHERE (estado IN ('CONFIRMADA', 'ATENDIDA'));
```

So even if two people book at the same moment, the database rejects the second appointment.

### 4. Time comes from an injected clock

Schedule and reminder rules depend on the time. All the code uses an injected `Clock`, and the architecture test forbids `LocalDateTime.now()` without a clock. This makes it possible to test "what happens at 7:59 and at 8:00" without waiting.

Continuous integration found a real bug thanks to this: with the JVM in UTC, saved dates moved 5 hours (Colombia is UTC-5). It was fixed and a test now protects it.

### 5. Tests against a real PostgreSQL

The API tests use **embedded PostgreSQL**, not a different in-memory database. This way the constraints, types and migrations are tested as they work in production. Today there are 712 tests with 95% line coverage.

### 6. Least privilege in the database

The API connects with a user that only has the permissions it needs on each table. Migrations run separately, in a service that runs before the API and then stops.

### 7. Reminders without making the architecture complex

Reminders are sent by a scheduled task (`@Scheduled`) that checks every hour which appointments are coming, instead of adding queues or extra services. The system respects the daily limit of the email provider with an atomic counter in the database, and retries with a limit.

### 8. A careful scope

For a small clinic I decided **not** to include an online payment gateway (payments are recorded manually), real-time messaging or electronic invoicing in this version. Each exclusion is documented with its reason.

## Security, without sensitive details

- JWT session in an `HttpOnly` cookie and rotation of the signing key.
- Role permissions on every endpoint, checked by tests.
- Lockout after several failed attempts, and messages that do not reveal if an account exists.
- Audit of financial changes, consent signatures and clinical record views through shared access.
- OWASP ZAP dynamic scan with no failures, and secret scanning with gitleaks.
- No secrets, keys or patient data are stored in the repository.

The server configuration is not published on purpose.

## Documentation as part of the product

The project has functional and non-functional requirements, use cases with a traceability matrix, a **data dictionary that is the single source of truth for the model**, more than 250 numbered design decisions, diagrams (entity relationship, class, sequence, life cycle, architecture and deployment), a test plan, a security plan and a deployment plan. An automatic checker makes sure that all of this stays consistent with the code.
