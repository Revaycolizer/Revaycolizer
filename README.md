# Revaycolizer

**Backend & Platform Engineer** — Rust · gRPC · PostgreSQL · Kubernetes  
Dar es Salaam, Tanzania (UTC+3) — full overlap with European hours, mornings with the US.

I build and operate production backends end to end: schema, API, deployment, monitoring, backup and recovery.

---

### Production systems

**[Hakiki](https://hakiki.aimsoftwares.com)** — Consent-first identity and business verification (KYC/KYB) for Tanzania: verification lifecycle, risk scoring, review cases, webhooks and an append-only audit trail.
`Rust` · `Axum` · `SQLx` · `PostgreSQL` · `Docker`

**[CRAV](https://crav.aimsoftwares.com)** — Services marketplace: provider categories and ratings, bookings, and end-to-end encrypted messaging between clients and providers.
`Bun` · `Elysia` · `PostgreSQL` · `Stripe` · `Nginx`

**[Leave Management ERP](https://erp.aimsoftwares.com)** — Multi-tenant HR platform: organisations, roles and permission groups, leave requests, and document approval workflows with an approval audit log.
`Rust` · `Actix Web` · `PostgreSQL`

**[Overseer](https://overseer.aimsoftwares.com)** — Local AI operator: visual workflow orchestration, multi-agent system design, embedded Python for tool binding and an agentic browser runtime.
`Rust` · `TypeScript`

### Open source

Merged upstream:

- **[supabase/etl](https://github.com/supabase/etl)** — Postgres logical replication engine. Restricted the parent primary-key fallback to declarative partitions ([#1117](https://github.com/supabase/etl/pull/1117)) and pinned the keyless partitioned root decode failure in a regression test ([#1119](https://github.com/supabase/etl/pull/1119)).
- **[richiemcilroy/Tov](https://github.com/richiemcilroy/Tov)** — TypeScript-shaped language compiling to native binaries. Four fixes to the npm/Bun compatibility layer, including error propagation across the JS↔native boundary ([#66](https://github.com/richiemcilroy/Tov/pull/66), [#78](https://github.com/richiemcilroy/Tov/pull/78), [#82](https://github.com/richiemcilroy/Tov/pull/82), [#83](https://github.com/richiemcilroy/Tov/pull/83)).
- **[bendlang/bend](https://github.com/bendlang/bend)** — Massively parallel high-level language. Fixed the JS IO channel to drain from a ring buffer instead of buffering without bound ([#1851](https://github.com/bendlang/bend/pull/1851)).

### Systems work

**ForgeGuard** — High-availability controller that keeps CI/CD running across GitHub Actions and Gitea Actions during outages. Leader election and fencing on Kubernetes Leases, no split-brain, zero-downtime pipeline handover.

**Infrastructure** — S3-compatible automated PostgreSQL backups with dynamic scheduling, recovery workflows and Slack alerting; CI/CD, monitoring and Linux hardening on self-managed servers.

---

**Open to** fully remote backend, platform and infrastructure roles worldwide.
[albinuslucas@gmail.com](mailto:albinuslucas@gmail.com) · [github.com/Revaycolizer](https://github.com/Revaycolizer)
