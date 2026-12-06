# TarantulApp

Full-stack web and Android app for tarantula keepers: track a collection (feedings, molts, photos),
share it with a community, and buy from verified vendors. It is a real product that I design, build and
operate on my own.

- **Backend:** Java 17 · Spring Boot 3.2 · Spring Security + JWT · Spring Data JPA · PostgreSQL · Flyway
- **Frontend:** React 18 · Vite · React Router · i18n (EN / ES / FR) · Capacitor 8 (Android)
- **Quality:** JUnit / Spring Boot tests (H2) · Playwright end-to-end smoke tests · GitHub Actions CI
- **Ops:** Railway (API) · Vercel (web) · Sentry · Actuator health checks · structured JSON logs

> Backend entry point: [`backend/`](backend) · Frontend: [`frontend/`](frontend) · Engineering notes: [`docs/ops/`](docs/ops)

## What I would point you to in an interview

| Topic | Where to look |
|---|---|
| Layered architecture (controller → service → repository → entity) | `backend/src/main/java/com/tarantulapp/` |
| Authentication: JWT, password hashing, token blacklist | `config/SecurityConfig.java`, `util/JwtUtil.java`, `service/TokenBlacklistService.java` |
| Abuse protection: per-endpoint rate-limit filters (in-memory, optional Redis), hCaptcha on sign-up | `security/*RateLimitFilter.java`, [`docs/ops/abuse-defenses.md`](docs/ops/abuse-defenses.md) |
| Schema evolution: 135 versioned Flyway migration files, plus a test that guards against duplicate versions | `backend/src/main/resources/db/migration/`, `FlywayMigrationVersionTest` |
| Observability: correlation ID per request, JSON logs, protected metrics | [`docs/ops/observability.md`](docs/ops/observability.md), `security/CorrelationIdFilter.java` |
| Supply-chain checks: Trivy + `npm audit` on every PR and weekly | `.github/workflows/security.yml` |
| Responsible disclosure policy | [`docs/SECURITY.md`](docs/SECURITY.md) |

## Security notes

- Passwords are hashed with BCrypt; the app refuses to start without a `JWT_SECRET` of at least 32 characters
  (no default value — an earlier version had a development default, removed in
  *"Remove default JWT secret so the app fails fast without JWT_SECRET"*).
- Secrets come only from environment variables; `.env` and local property files are git-ignored.
- Rate limits on authentication, chat, public feeds and reporting endpoints return HTTP 429.
- Known limitation: the default rate-limit buckets are per instance; horizontal scaling needs the Redis implementation.

## Run it locally

Requirements: Java 17, Maven 3.9+, Node 20+, PostgreSQL 14+ (or Docker).

```bash
# 1. Database
docker run --name tarantulapp-pg -e POSTGRES_PASSWORD=change-me -e POSTGRES_DB=tarantulapp -p 5432:5432 -d postgres:16

# 2. Backend (Flyway creates the schema on startup)
cd backend
cp src/main/resources/application-local.properties.SAMPLE src/main/resources/application-local.properties
#    edit it: set the datasource password and a JWT secret (openssl rand -base64 48)
mvn spring-boot:run -Dspring-boot.run.profiles=local

# 3. Frontend (proxies /api to :8080)
cd ../frontend
npm ci && npm run dev
```

## Tests

```bash
cd backend  && mvn -B clean test     # 100+ tests on an in-memory H2 database
cd frontend && npm run test:e2e      # Playwright smoke tests (build + browser)
```

## How I work, honestly

I use AI coding assistants (mostly Claude) to speed up implementation. I decide the architecture and the data model,
review what gets merged, and write and run the tests. About three quarters of the commits on `main` are mine; the
rest were made with an assistant. I am happy to walk through any part of the code and explain why it is built the way it is.

---

**FR —** TarantulApp est une application web et Android (Spring Boot + React + PostgreSQL) pour les éleveurs de
tarentules : suivi de collection, communauté et marché de vendeurs vérifiés. Je l'ai conçue, développée et mise en
production moi-même, avec l'aide d'assistants IA pour accélérer l'implémentation.
