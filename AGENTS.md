# AGENTS.md

## Repository purpose

OpenFamily is an open-source, self-hosted family organizer. It uses:

- `client/`: React 19, TypeScript, Vite, Tailwind CSS, i18next, PWA support, and Capacitor Android.
- `server/`: Express, TypeScript, PostgreSQL, WebSockets, and optional integrations/AI providers.
- `shared/`: TypeScript types and constants shared by the client and server.
- `docker/`, `packaging/`, `installer/`, and `scripts/`: deployment and release tooling.

Read `README.md` for product behavior, `CONTRIBUTING.md` for contributor expectations, and `API.md` for the public API. The AGPL license applies; preserve the existing license headers and attribution where present.

## Working rules

- Keep changes focused and preserve backward compatibility between the web app, API, Android build, Docker deployments, and existing databases.
- Follow existing TypeScript, route, migration, translation, and test patterns. Do not introduce a framework or build system for a small change.
- Use parameterized PostgreSQL queries. Never put credentials, personal data, or family content into logs or fixtures.
- Apply authentication and family/ownership checks at every server entry point. Do not assume route membership or client-side checks are sufficient.
- Preserve privacy and self-hosting behavior. Keep secrets in environment variables and never add private/hosted-build files or markers to this public repository.
- Add or update tests for behavior that changes. Do not merely test constants or restate implementation details.
- Keep comments concise and explain non-obvious intent, not obvious actions.

## Repository map

- `client/src/pages/`: top-level application screens.
- `client/src/components/`: reusable UI and feature components.
- `client/src/contexts/` and `client/src/hooks/`: shared client state and browser integrations.
- `client/src/lib/`: API, formatting, notification, and utility helpers.
- `client/src/i18n/locales/`: translations. English is the canonical locale.
- `server/src/routes/`: Express routers and HTTP behavior.
- `server/src/lib/`: domain helpers and cross-route services.
- `server/src/middleware/`: authentication and authorization middleware.
- `server/src/migrations/registry.ts`: shipped versioned migrations.
- `server/src/db.ts`: PostgreSQL setup, base schema, and migration startup.
- `server/test/`: Vitest integration tests.
- `shared/src/`: source shared by client and server.
- `.github/workflows/ci.yml`: the enforced build and test matrix.

## Local setup

Required tools:

- Node.js 22.12 or later (CI uses Node 26).
- npm 10 or later.
- Docker for PostgreSQL and deployment smoke tests.

Install all workspaces:

```bash
npm run install:all
```

For the normal development database:

```bash
cp .env.example .env
docker compose up -d postgres
npm run dev:server
npm run dev:client
```

The API normally runs at `http://localhost:3001` and the client at `http://localhost:5173`.

## Validation commands

Run the narrowest relevant checks before broad validation:

```bash
npm run build:shared
npm run build:server
npm run build:client
npm run check:i18n
npm run check:public
```

Run the full build for cross-workspace changes:

```bash
npm run build
```

Server tests require PostgreSQL. The test database name must end in `_test`; Vitest refuses a real-looking database name. A local test database can be started with:

```bash
docker run -d --name openfamily-test-db -p 5432:5432 \
  -e POSTGRES_USER=openfamily \
  -e POSTGRES_PASSWORD=openfamily \
  -e POSTGRES_DB=openfamily_test \
  postgres:16-alpine
```

Then run:

```bash
cd server
POSTGRES_HOST=localhost POSTGRES_USER=openfamily POSTGRES_PASSWORD=openfamily \
  POSTGRES_DB=openfamily_test JWT_SECRET=any-long-secret-of-at-least-32-characters \
  npm test
```

CI additionally runs API and all-in-one Docker smoke tests. Use `npm run smoke:api` only when the matching stack and environment from `.github/workflows/ci.yml` are available.

## Database migrations

- Add new schema changes to `server/src/migrations/registry.ts`; append migrations instead of editing or removing shipped entries.
- Give each migration a stable namespaced id such as `core/0007-short-description`.
- Versioned migrations run once in a transaction. Do not mark migrations idempotent by changing shipped migration entries.
- Keep base-schema initialization in `server/src/db.ts` and versioned changes in the registry.
- For every new table that refers to a user/family, update `server/src/lib/familyData.ts` if ownership transfer must include or reset that data.
- Never alter an existing migration after it has shipped.

## API and server changes

- Mount routes from `server/src/app.ts` and keep route implementations in `server/src/routes/`.
- Return the established `{ success: true, data: ... }` success envelope and `{ success: false, error: ... }` error envelope.
- Add public API operations to `server/src/lib/openapi.ts` and update `API.md` when the operation is intended for API tokens or integrations.
- Use `server/src/lib/safeFetch.ts` and the outbound request protections for user-controlled URLs.
- Keep public and private build boundaries intact: do not copy hosted-only billing, quota, paywall, or credential code into this repository.
- Use `server/src/db.ts`'s type parsers and transaction helpers. Register transaction side effects only after commit where ordering matters.

## Client and localization changes

- Use existing UI primitives in `client/src/components/ui/` and existing API/context patterns before adding abstractions.
- Keep PWA, offline, and Capacitor/native behavior in mind for browser-only APIs.
- Add interface text to `client/src/i18n/locales/en/` and to every complete locale listed in `client/src/i18n/complete-languages.json`.
- If a translation cannot be completed, leave the English text in the untranslated complete-languages entry and report the omission. Translation in-progress locales may remain partial.
- Preserve i18next placeholder names and plural forms; `npm run check:i18n` enforces locale structure and interpolations.

## Android APK

For a local debug APK, install Node.js, JDK 21, and the Android SDK, then run:

```bash
npm run install:all
npm run build:shared
cd client
npm run android:add   # first time only; client/android is committed
npm run cap:sync      # builds the native web assets and syncs Capacitor
cd android
./gradlew assembleDebug --no-daemon
```

On Windows, use `.\gradlew.bat assembleDebug --no-daemon`. The debug APK is at `client/android/app/build/outputs/apk/debug/app-debug.apk`. For the GitHub Actions APK workflow, release downloads, or Play Store signing, see `docs/MOBILE.md`.

## Testing conventions

- Server tests live in `server/test/*.test.ts` and run against a real PostgreSQL instance.
- Tests reset the shared database between cases. Never point tests at a database whose name does not end in `_test`.
- Prefer behavior-level Vitest tests covering authorization, family isolation, migrations, and response shape.
- When changing public API behavior, add or update the OpenAPI test and route coverage.

## Pull request completion

Before handing off a change, summarize:

1. What changed and why.
2. Relevant files or areas.
3. Exact validation commands run and their results.
4. Any test or platform coverage that was not run.

Use `.github/pull_request_template.md` when opening a pull request and follow `CONTRIBUTING.md` for review expectations.
