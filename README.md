<p align="center">
  <img src="assets/hero.svg" alt="Revaycolizer: backend and platform engineer. Rust, Postgres, gRPC, Kubernetes. UTC+3, overlapping Europe all day and the US in the morning." width="100%">
</p>

I build and run backends end to end: schema, API, deployment, monitoring, backup and recovery. I also send fixes upstream to the databases and compilers I rely on.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <img alt="8 merged pull requests, 4 upstream projects, 4 live products" src="assets/stats-light.svg" width="100%">
</picture>

<p>
  <a href="#live-products">Live products</a> ·
  <a href="#selected-work">Selected work</a> ·
  <a href="#say-hello">Contact</a>
</p>

## Live products

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/product-hakiki-dark.svg">
  <img alt="Hakiki: Consent-first identity and business verification (KYC/KYB) for Tanzania: a verification lifecycle, risk scoring, review cases, webhooks and an append-only audit trail" src="assets/product-hakiki-light.svg" width="100%">
</picture>

Consent-first identity and business verification (KYC/KYB) for Tanzania: a verification lifecycle, risk scoring, review cases, webhooks and an append-only audit trail. It is a sandbox today: telco identity works and the other sources are mocked. [hakiki.aimsoftwares.com](https://hakiki.aimsoftwares.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/product-crav-dark.svg">
  <img alt="CRAV: A services marketplace with an Expo mobile app: provider categories and ratings, bookings, quotes, and end-to-end encrypted messages between clients and providers" src="assets/product-crav-light.svg" width="100%">
</picture>

A services marketplace with an Expo mobile app: provider categories and ratings, bookings, quotes, and end-to-end encrypted messages between clients and providers. [crav.aimsoftwares.com](https://crav.aimsoftwares.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/product-erp-dark.svg">
  <img alt="Leave Management ERP: A multi-tenant HR platform: organisations, roles and permission groups, leave requests and approval workflows with an audit log" src="assets/product-erp-light.svg" width="100%">
</picture>

A multi-tenant HR platform: organisations, roles and permission groups, leave requests and approval workflows with an audit log. [erp.aimsoftwares.com](https://erp.aimsoftwares.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/product-overseer-dark.svg">
  <img alt="Overseer: A local AI operator: visual workflow orchestration, multi-agent design, embedded Python for tool binding and an agentic browser runtime" src="assets/product-overseer-light.svg" width="100%">
</picture>

A local AI operator: visual workflow orchestration, multi-agent design, embedded Python for tool binding and an agentic browser runtime. [overseer.aimsoftwares.com](https://overseer.aimsoftwares.com)


## Selected work

### Design file in, web and Android app out: [screen2app](https://github.com/Revaycolizer/screen2app)

A generator that turns a Canvas design (JSON) into an app for [One](https://onestack.dev). Same design and flags give the same bytes, and the generator makes no network call. Generated apps include form validation (built-in, Zod, Valibot or ArkType), retries, a circuit breaker and paginated lists. Android runs on sample data or a server URL you pass at build time.

<img alt="The same Pantry screen as a web build on the left and running on an Android emulator on the right" src="assets/screen2app-pantry.png" width="100%">

Three example apps build for web and were built and run on an Android emulator, with a test suite of 631 tests under both Bun and Node. Not done yet: shadows on Android, and iOS and macOS builds (they need a Mac).

### CRAV: an Expo app on an Elysia backend

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/crav-arch-dark.svg">
  <img alt="CRAV architecture: an Expo app talks to an Elysia API on Bun over HTTPS and a WebSocket. The API uses PgBouncer in front of PostgreSQL, and Stripe for payments." src="assets/crav-arch-light.svg" width="100%">
</picture>

A load test I ran against the authenticated API:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/crav-load-dark.svg">
  <img alt="Load test results: 300,000 requests, 0 failed, 1,000 per second for 5 minutes, p95 153 milliseconds" src="assets/crav-load-light.svg" width="100%">
</picture>

### Draining a JS channel in linear time: bendlang/bend

The channel buffer drained with `Array.shift()`, which moves every remaining value on V8, so emptying it was quadratic. I replaced it with a ring buffer, kept FIFO order across wrap, close and drain, and added a test with a 100,000-slot buffer. [#1851](https://github.com/bendlang/bend/pull/1851)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/bend-dark.svg">
  <img alt="Bar chart: draining 200,000 buffered values took 3.66 seconds with Array.shift and 0.15 seconds with a ring buffer" src="assets/bend-light.svg" width="100%">
</picture>

### A silently dropped error: richiemcilroy/Tov

Tov compiles a TypeScript-shaped language to native binaries and runs npm packages through a Bun-compatible layer. I fixed this bug ([#83](https://github.com/richiemcilroy/Tov/pull/83)) and the same class of bug at the JS to native boundary: a throwing property read used to trap the whole process, and now a failing request gets the framework's 500 while the server keeps serving ([#66](https://github.com/richiemcilroy/Tov/pull/66), [#82](https://github.com/richiemcilroy/Tov/pull/82)). I also made `Bun.serve` send Bun's own `content-type` for Responses built in JavaScript ([#78](https://github.com/richiemcilroy/Tov/pull/78)).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tov-dark.svg">
  <img alt="Code example and result: calling a function through a value used to print 0 and drop its error; after the fix the error is thrown and caught." src="assets/tov-light.svg" width="100%">
</picture>

### One bad row stops the pipeline: supabase/etl

I pinned this failure in a regression test so it cannot return unnoticed ([#1119](https://github.com/supabase/etl/pull/1119)), and narrowed a primary-key fallback that misclassified legacy inheritance children ([#1117](https://github.com/supabase/etl/pull/1117)).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/etl-failure-dark.svg">
  <img alt="Flow: an update on a leaf table with full replica identity reaches ETL through the root publication, which has no key, so ETL raises a ConversionError and the pipeline halts." src="assets/etl-failure-light.svg" width="100%">
</picture>

### A call killed mid-run: taskdeskdev/taskdesk

An agent platform that shares one connector process between tool calls and closes it after 15 idle minutes. The idle timer was armed when a call started and never renewed, so any call longer than 15 minutes was cut off with `Connection closed`, although the call timeout is 30. I counted calls in flight and re-armed the timer for the remaining time ([#1833](https://github.com/taskdeskdev/taskdesk/pull/1833)). The test fails on the old code and passes on the new, and it uses a mocked clock instead of sleeping.

### Who may deploy right now: ForgeGuard

A controller for CI/CD failover between GitHub Actions and Gitea Actions. It answers one question and enforces the answer: which CI provider may deploy to production. Feature complete, with 248 tests that need no cluster. It has not run against a real outage yet, and its README says so.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/forgeguard-dark.svg">
  <img alt="ForgeGuard: GitHub Actions and Gitea Actions ask a deployment gate, which allows only the Kubernetes Lease holder to deploy to production. A controller outside both CI systems probes them and holds the lease." src="assets/forgeguard-light.svg" width="100%">
</picture>

Also: S3-compatible PostgreSQL backups with dynamic scheduling, recovery workflows and Slack alerts; CI/CD, monitoring and Linux hardening on self-managed servers.

## Say hello

Open to fully remote backend, platform and infrastructure roles, worldwide. Based in Dar es Salaam (UTC+3), so working hours overlap Europe fully and the US in the morning.

Reach me here on GitHub: open an issue or discussion on any repo of mine, or follow [@Revaycolizer](https://github.com/Revaycolizer).
