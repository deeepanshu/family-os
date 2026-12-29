# Family OS

iOS-only family management app. Health is the first facet.

## Locked Stack

- SwiftUI iOS app.
- Bun + Hono TypeScript backend.
- Supabase Auth with Sign in with Apple.
- Supabase Postgres.
- Drizzle.
- Supabase Storage.
- APNs notifications.
- Production API at `https://familyos.deepanshujain.me` (Cloudflare Tunnel).

## API

Base URL:

```text
https://familyos.deepanshujain.me/health/api/v1
```

Local API URL:

```text
http://localhost:3001/health/api/v1
```

## Environments

The iOS app has two build-time environments:

- `local` - Debug builds. Uses `http://localhost:3001/health/api/v1`, which points
  at the local Bun API from the iOS simulator. The local API uses Docker
  Postgres through `DATABASE_URL`.
- `release` - Release builds. Uses
  `https://familyos.deepanshujain.me/health/api/v1`. Release database storage is
  Supabase Postgres.

Both environments use Supabase Auth for real Sign in with Apple. The local
backend can bypass Supabase only for smoke tests when
`HEALTH_API_ENABLE_DEV_AUTH=true` and the app uses `dev-token` from the debug
developer sheet.

## Phase 1

- Family setup.
- Family profiles.
- Family invites.
- Blood pressure readings.
- Blood sugar readings.
- Custom reminders.
- Push notifications.
- HealthKit-only import for Apple Health readings.

See [Ask](docs/ask.md).

## Local Setup

Install dependencies:

```sh
npm install
```

Ensure Docker is running (OrbStack on macOS via `orbctl start`, or Docker Engine on Debian):

```sh
docker info >/dev/null 2>&1
```

Start local Postgres and apply migrations:

```sh
npm run db:up
npm run db:migrate:local
npm run db:seed:local
```

`db:seed:local` writes demo HealthKit history for the Debug `dev-token` user
(`00000000-0000-4000-8000-000000000001`). Run the API with
`HEALTH_API_ENABLE_DEV_AUTH=true` as below, then open a Debug build and tap
**Continue**. Switch **Profile** to **MJ** for a second member with BP only.
The command refuses `NODE_ENV=production` and non-loopback `DATABASE_URL`.

Generate and apply database migrations through Drizzle Kit:

```sh
npm run db:generate
npm run db:migrate
```

`db/schema/health.ts` owns app table structure. Supabase RLS policies,
`auth.users` foreign keys, and triggers live as custom SQL inside the same
Drizzle migration folder and are applied by Drizzle's migration journal. The
local migration helper only adds a local Supabase Auth shim before invoking
Drizzle.

Run backend checks:

```sh
npm run typecheck
npm test
```

Run the Health API with Bun:

```sh
npm run api:dev
```

Backend environment placeholders are documented in `.env.example`. Empty
placeholders are treated as unset. `NODE_ENV` defaults to `development`,
`PORT` defaults to `3001`, and local Docker Postgres uses
`postgres://family_os:family_os@localhost:5432/family_os`.

For local smoke tests only, set both `HEALTH_API_ENABLE_DEV_AUTH=true` and
`HEALTH_API_DEV_AUTH_USER_ID=<uuid>`, then call protected endpoints with
`Authorization: Bearer dev-token`. The bypass is rejected in production.

Build the iOS shell:

```sh
xcodebuild \
  -project apps/ios/FamilyOS.xcodeproj \
  -scheme FamilyOS \
  -sdk iphonesimulator \
  -destination 'generic/platform=iOS Simulator' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

## CI and Local Hooks

GitHub Actions `.github/workflows/ci.yml` is the merge gate for `main` and
pull requests.

- Workspace Typecheck always runs.
- API Tests and Drizzle Migrations run when API, shared, or db paths change.
- iOS Build and Test runs when iOS app sources change.
- Merge Gate waits for the jobs that apply and is the required check.

CI uses fake JWT/Supabase values only; no production secrets are included.

## Xcode Cloud Releases

### TestFlight

1. Push the branch.
2. GitHub → **Actions → TestFlight → Run workflow**. Use workflow from that
   branch.
3. **Review deployments** → approve.
4. Wait for TestFlight processing.

### App Store Archive

1. GitHub → **Actions → App Store Archive → Run workflow** from `main`.
2. **Review deployments** → approve.
3. Attach the build in App Store Connect and submit.

Repo secrets: `APP_STORE_CONNECT_ISSUER_ID`, `APP_STORE_CONNECT_KEY_ID`,
`APP_STORE_CONNECT_PRIVATE_KEY`.

Install the repo-managed local git hooks for faster pre-commit and pre-push
feedback:

```sh
npm run hooks:install
```

- `pre-commit` runs `npm run typecheck`.
- `pre-push` runs the Health API typecheck and unit tests. Postgres/RLS
  integration tests and iOS build/test are skipped locally by default; CI covers
  them.
