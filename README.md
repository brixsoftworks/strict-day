# Strict Day

Strict Day is an Android app for enforcing a daily schedule on your own
device. You plan the day, the app locks your apps during task windows, you
do the work, and the app verifies you actually did it before moving on.

The product flow is linear and enforced:

```
SCHEDULE  ->  LOCK  ->  WORK  ->  VERIFY  ->  UNLOCK
```

## Honesty model

Strict Day is built around an honesty contract:

- **No fake verifications.** Verification providers return `NotConnected`
  until real credentials are configured, and no simulated events are ever
  injected. A `VERIFIED` status always means the server confirmed evidence.
- **Server-side verification.** The device only uploads normalized evidence
  events (`verification_events`). The `verify-task` edge function evaluates
  rules on the server against those events and records the verdict in
  `verification_state` plus an append-only `audit_events` log. The client
  never decides its own pass mark.
- **Capabilities are reported, not faked.** The device reports what it can
  and cannot enforce (`SUPPORTED`, `PARTIALLY_SUPPORTED`,
  `REQUIRES_DEVICE_OWNER`, `REQUIRES_USER_PERMISSION`, `NOT_AVAILABLE`).
  Strict and Iron modes degrade honestly when a device cannot provide the
  required enforcement primitives.

## Features

- Compose UI with Material 3 (onboarding, home, schedule, task editor,
  active task, verification, night planner, integrations, analytics,
  settings).
- Schedule planner: resolves sleep windows (including those crossing
  midnight), reserves fixed commitments, prioritizes tasks, and flags
  conflicts/unscheduled tasks.
- Enforcement: per-task device policies (none/normal/focus/strict/iron) with
  app allow/block lists, applied through `DevicePolicyManager` when the
  device is a Device Owner, plus a device admin receiver and background
  scheduling via WorkManager.
- Persistence: Room entities mirroring the Supabase schema, DataStore-backed
  preferences, encrypted storage for secrets (`security-crypto`).
- WorkManager workers: schedule activation, verification polling, and daily
  sync (sync will be wired to Supabase once auth is configured).
- 29 unit tests covering the planner, constraint solver, schedule validator,
  and verification rule evaluation.

## Tech stack

| Layer        | Choice                                                            |
| ------------ | ----------------------------------------------------------------- |
| UI           | Jetpack Compose, Material 3, Navigation Compose                   |
| DI           | Hilt (with `HiltWorkerFactory` for WorkManager)                   |
| Persistence  | Room, DataStore Preferences, `security-crypto`                    |
| Background   | WorkManager (`@HiltWorker`)                                       |
| Verification | github / google_docs / notion / fitness providers (honest stubs)  |
| Backend      | Supabase (Postgres + RLS, edge functions)                         |
| Build        | Kotlin 2.1.0, AGP 8.7.3, Gradle 8.11.1, minSdk 26 / targetSdk 35   |

## Project layout

```
app/src/main/java/com/strictday/
  domain/       models, repositories (interfaces), use cases
  data/         Room entities + DAOs, mappers, repository impls, DataStore
  enforcement/  device-policy engine + capability detection
  verification/ providers, normalizer, server-side rule engine
  planner/      constraint solving and scheduling
  worker/       WorkManager workers and boot receiver
  ui/           screens, viewmodels, navigation, theme
  security/     encryption + device identity
  di/           Hilt modules

supabase/
  migrations/   initial schema (RLS on every table)
  functions/    verify-task edge function (server-side rule evaluation)
```

## Building

Prerequisites: JDK 17, Android SDK 35.

```sh
export JAVA_HOME=/path/to/jdk17
export ANDROID_HOME=/path/to/Android/Sdk
export ANDROID_SDK_ROOT=$ANDROID_HOME

./gradlew assembleDebug
./gradlew testDebugUnitTest
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Environment

Copy `.env.example` and fill in your values. To turn on device -> cloud sync, set
`SUPABASE_URL`, `SUPABASE_ANON_KEY`, and `SUPABASE_SYNC_ENABLED` as BuildConfig
fields in `app/build.gradle.kts` (they default to empty/off). The anon key is
not a secret and is safe to ship; `SERVICE_ROLE_KEY` and provider webhook
secrets are server-only and belong in the Supabase project secrets, never in
the app.

## Local Supabase

```sh
cp supabase/.env.example supabase/.env   # if provided
supabase start
supabase db push
supabase functions serve verify-task --env-file supabase/.env
```

The migration creates all tables with row-level security enabled; no table is
readable or writable except as the owning user.

## Scope notes

- Integration cards for GitHub, Google Docs, Notion, and fitness providers
  are connectivity scaffolding; provider payloads return `NotConnected`
  until account linking is implemented.
- The Supabase remote repository layer (device -> cloud sync) is a declared
  follow-up; `SyncWorker` currently schedules without a network sink.
- Strict/Iron enforcement requires Device Owner provisioning or root; the
  app detects what a device can do and reports it honestly.

## License

Proprietary. Not for redistribution without permission.