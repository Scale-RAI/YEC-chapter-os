# FGBMI Chapter OS

Role-based web platform for the FGBMI Young Executives chapter in Accra: member database, dues,
attendance, and (coming next) visitors, breakfast tickets, finance projection, tasks and dashboards.

## Documentation

| Document                                                                 | What it holds                                                     |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| [PRD](docs/PRD.md)                                                       | Problems solved, scope, module requirements and their status      |
| [Architecture](docs/ARCHITECTURE.md)                                     | Modules, request flow, cross-cutting concerns, stack review       |
| [Domain model](docs/DOMAIN_MODEL.md)                                     | Business concepts, invariants, status life cycles, events         |
| [Database schema](docs/DATABASE_SCHEMA.md)                               | ERD, tenant boundaries, constraints, migrations                   |
| [API specification](docs/API_SPECIFICATION.md)                           | Conventions, built and planned endpoints                          |
| [RBAC](docs/RBAC.md)                                                     | Roles, permission matrix, field-level privacy, menu visibility    |
| [Roadmap](docs/ROADMAP.md)                                               | Gap analysis, milestones M1–M6, test and acceptance coverage      |
| [Assumptions and open questions](docs/ASSUMPTIONS_AND_OPEN_QUESTIONS.md) | Questions for chapter leaders, defaults in use                    |
| [Decision log](docs/DECISION_LOG.md)                                     | Every architectural and business decision, with status            |
| [openapi.json](docs/openapi.json)                                        | Generated API contract (also at `http://localhost:4000/api/docs`) |

## Status

Governing brief: Master Project Prompt v0.1 (14 Dec 2026). Full gap analysis in [docs/ROADMAP.md](docs/ROADMAP.md).

| Area                                                                                 | State                                                            |
| ------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| Authentication, RBAC, chapter tenancy and hierarchy, units, settings, audit log page | Built (M1)                                                       |
| Membership (statuses, photos, import, history), cards (replacement, print log), dues | Built (M1–M2), with payment verification and reports (CSV/Excel) |
| Meetings and attendance (door check-in, analytics)                                   | Built                                                            |
| Breakfast tickets and follow-ups                                                     | M3                                                               |
| Teams and tasks                                                                      | M4 (units and roles already work)                                |
| Finance ledger, dashboards, reports, announcements                                   | M5                                                               |
| Hardening (RLS, E2E) and pilot                                                       | M6                                                               |

## Repository layout

```
apps/api         NestJS REST API (modular monolith), Prisma, PostgreSQL
apps/web         Next.js (App Router) web app, mobile-first, PWA-ready
packages/shared  Zod schemas, permission catalogue, enums, money/phone/date helpers
docs/            PRD, generated OpenAPI
```

## Getting started

Requirements: Node 20+ (22 LTS recommended), pnpm 10, PostgreSQL 16+.

```bash
pnpm install
cp apps/api/.env.example apps/api/.env        # then set JWT_SECRET to a long random string
cp apps/web/.env.example apps/web/.env.local
```

### Database

**With Docker:** `docker compose up -d` starts Postgres on port 5433 (and creates `chapter_os_test`).

**Without Docker** (e.g. Windows with PostgreSQL installed), run a project-local instance on port 5433:

```bash
initdb -D .pgdata -U postgres --auth=trust -E UTF8
pg_ctl -D .pgdata -o "-p 5433" -l .pgdata/server.log start
psql -U postgres -h localhost -p 5433 -c "create database chapter_os" -c "create database chapter_os_test"
```

`.pgdata/` is git-ignored. Trust auth is for local development only.

### Run

```bash
pnpm db:migrate      # apply migrations
pnpm db:seed         # demo chapter, ~60 members, 6 months of meetings and attendance
pnpm dev             # API on :4000, web on :3000
```

Open http://localhost:3000. The web app proxies `/api/v1/*` to the API (same origin), so auth
cookies are first-party.

### Demo logins

Password for all demo users: `Password123!` (override with `SEED_PASSWORD` before seeding).

| Role                               | Login (phone or email)                       |
| ---------------------------------- | -------------------------------------------- |
| President                          | `0240000001` / president@demo.chapter-os.app |
| Vice President                     | `0240000002`                                 |
| Secretary                          | `0240000003`                                 |
| Membership Lead                    | `0240000004`                                 |
| Membership Officer (door check-in) | `0240000005`                                 |
| Finance Lead                       | `0240000006`                                 |
| Finance Officer                    | `0240000007`                                 |
| Publicity Lead                     | `0240000008`                                 |
| Ordinary member (portal only)      | `0240000009`                                 |
| Platform admin                     | admin@demo.chapter-os.app                    |

All demo data is fictional. **Never run the seed against production.**

## Scripts

| Command                                       | What it does                                                                 |
| --------------------------------------------- | ---------------------------------------------------------------------------- |
| `pnpm dev`                                    | Run API and web in watch mode                                                |
| `pnpm build`                                  | Build shared, API and web                                                    |
| `pnpm lint` / `pnpm format`                   | ESLint / Prettier across the monorepo                                        |
| `pnpm typecheck`                              | TypeScript checks for every package                                          |
| `pnpm test`                                   | Unit tests + API integration tests (needs the `chapter_os_test` database)    |
| `pnpm db:migrate`                             | Create/apply Prisma migrations (development)                                 |
| `pnpm --filter @chapter-os/api db:deploy`     | Apply migrations in production                                               |
| `pnpm db:seed`                                | Sync permissions/roles and load demo data (skips if the demo chapter exists) |
| `pnpm --filter @chapter-os/api db:sync-roles` | Production-safe: sync permissions and system roles only                      |
| `pnpm --filter @chapter-os/api openapi`       | Regenerate `docs/openapi.json`                                               |

The integration tests refuse to run unless `DATABASE_URL` ends in `_test`. They apply migrations
with `migrate deploy` and truncate tables in that database only.

## Architecture in brief

- **Modular monolith.** One NestJS app, one module per domain (`auth`, `units`, `members`, `cards`,
  `imports`, `subscriptions`, `meetings`, `attendance`, …). Modules use each other's services,
  never each other's tables.
- **Multi-tenancy.** Every tenant-owned table has `tenant_id`. Services use
  `prisma.forTenant(tenantId)`, a Prisma client extension that injects `tenant_id` into every
  read, write and filter ([tenant-scope.ts](apps/api/src/prisma/tenant-scope.ts)).
- **Authorization.** A central policy, `can(actor, action, resource)`, in
  [policy.ts](apps/api/src/policy/policy.ts). Each route declares `@RequirePermission(...)`, and a
  global guard denies routes with no declaration. Roles held on a unit apply to its whole subtree,
  never upward. Leads cannot grant permissions they don't hold. The matrix is encoded as tests in
  [policy.spec.ts](apps/api/src/policy/policy.spec.ts).
- **Permission catalogue** lives in [packages/shared/src/permissions.ts](packages/shared/src/permissions.ts)
  and is synced to the database by the seed (safe to re-run on deploy).
- **Audit log.** Written in the same transaction as the change. `audit_logs` and payment rows are
  protected by database triggers (append-only, void instead of delete).
- **Idempotency.** Check-in and payment endpoints accept an `idempotencyKey`. Retries and offline
  replays return the original record.
- **Money** is integer pesewas (`amount_minor`). **Dates**: timestamps in UTC; calendar dates as
  `DATE`; displayed in Africa/Accra.
- **Events.** `member.created`, `attendance.recorded`, `payment.recorded`, … are emitted after
  commit on the in-process bus, for future modules to subscribe to.
- **Validation.** Zod schemas in `packages/shared` are used by both the web forms and the API
  (`ZodPipe`). OpenAPI is generated from the same schemas.
- **Errors** always look like `{ "error": { "code", "message", "details?", "requestId" } }`.

### Permission matrix (modules A–C)

| Capability                            | President/VP | Secretary | Membership Lead | Membership Officer | Finance Lead | Finance Officer | Publicity Lead | Member      |
| ------------------------------------- | ------------ | --------- | --------------- | ------------------ | ------------ | --------------- | -------------- | ----------- |
| Read members (basic)                  | ✓            | ✓         | ✓               | ✓                  | ✓            | ✓               |                | own         |
| Sensitive member fields (DOB, email…) | ✓            | ✓         | ✓               |                    |              |                 |                | own         |
| Create/edit/import/erase members      |              |           | ✓               |                    |              |                 |                |             |
| Manage cards                          |              |           | ✓               |                    |              |                 |                | own (read)  |
| Manage meetings & schedule            |              | ✓         | ✓               |                    |              |                 |                |             |
| Record attendance                     |              |           | ✓               | ✓                  |              |                 |                |             |
| Attendance analytics                  | ✓            | ✓         | ✓               |                    |              |                 |                | own heatmap |
| Read dues                             | ✓            |           | ✓               |                    | ✓            | ✓               |                | own         |
| Record dues payments                  |              |           |                 |                    | ✓            | ✓               |                |             |
| Plans, generate dues, void, waive     |              |           |                 |                    | ✓            |                 |                |             |
| Manage units & roles                  | whole tree   |           | own subtree     |                    | own subtree  |                 | own subtree    |             |
| Audit log                             | ✓            |           |                 |                    |              |                 |                |             |

This table is a summary for readers. The source of truth is `SYSTEM_ROLES` in the shared package,
and the matrix in `policy.spec.ts` fails if a role's permissions change without the test being
updated.

## Deployment notes

- **Web:** Vercel (or any Node host). Set `API_URL` to the API's internal URL.
- **API:** any container host. Set `DATABASE_URL`, `JWT_SECRET` (≥32 chars), `COOKIE_SECURE=true`
  and `WEB_ORIGIN`. On each deploy run `pnpm --filter @chapter-os/api db:deploy` and then
  `pnpm --filter @chapter-os/api db:sync-roles`, which only syncs permissions and roles. Never run
  `db:seed` in production: it creates demo data.
- **Backups:** use the managed Postgres provider's daily backups (7-day retention minimum). Practise
  a restore with `pg_restore` into a scratch database at least once before go-live.

## Contributing

1. Branch from `main`; keep commits small and descriptive (`feat(api): …`, `fix(web): …`).
2. `pnpm lint && pnpm typecheck && pnpm test` must pass. The pre-commit hook formats staged files.
3. New endpoints must declare a permission and get an integration test. New permissions go in
   `packages/shared/src/permissions.ts` and the matrix test.
4. Schema changes: edit `schema.prisma`, run `pnpm db:migrate --name <change>`, and commit the
   migration. Never edit an applied migration.
5. Don't log request bodies or personal data.
