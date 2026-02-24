## Cursor Cloud specific instructions

### Overview

Object Manager is a monolithic Java 21 / Spring Boot 4.0.0-M3 web application for managing physical infrastructure objects (sites, customers, network devices, topology). It uses Gradle 8.14 (wrapper), JTE templates for server-side rendering, and an embedded H2 database for local development.

### Running the application

- **Dev mode:** `./gradlew bootRun` (starts on port 8080 with embedded H2 database)
- **Tests:** `./gradlew test` (uses in-memory H2, no external services needed)
- **Build:** `./gradlew build`
- No Docker, PostgreSQL, or external services are required for local development. The `compose.yaml` services (ActiveMQ, Pulsar, Zipkin) are unused by application code.

### Default credentials

On startup, three users are auto-created:
- `admin` / `admin` (ADMIN role)
- `engineer` / `engineer` (ENGINEER role)  
- `viewer` / `viewer` (VIEWER role)

### Known issues

- Several JTE templates (`customers/list.jte`, `admin/dashboard.jte`, `customers/detail.jte`) have pre-existing compilation errors with JTE 3.2.1: "Illegal HTML attribute name" due to `${expression}` syntax in HTML attribute name positions. These cause 500 errors on the homepage (`/`), admin dashboard (`/admin`), and customer detail views. The login page, customer creation form (`/customers/new`), and customer creation POST endpoint work correctly.

### Gotchas

- The H2 database stores files in `./data/objectdb`. Delete the `data/` directory for a clean state.
- JTE templates are resolved from `src/main/jte/` directory in dev mode (not compiled). Changes to `.jte` files take effect on next request.
- The application excludes MongoDB auto-configuration explicitly despite no MongoDB dependency.
- Liquibase and Flyway are both present. Liquibase runs on startup; Flyway migrations are also in the codebase.
