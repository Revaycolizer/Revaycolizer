<p align="center">
  <img src="assets/hero.svg" alt="Revaycolizer: backend and platform engineer. Rust, Postgres, gRPC, Kubernetes. UTC+3." width="100%">
</p>

I build and run production backends end to end: schema, API, deployment, monitoring, backup and recovery. Four of them are live right now, and I send fixes upstream to the databases and compilers I use.

<p>
  <a href="#-live-in-production">Production</a> ·
  <a href="#-merged-upstream">Open source</a> ·
  <a href="#-in-review-right-now">In review</a> ·
  <a href="#%EF%B8%8F-systems-work">Systems work</a> ·
  <a href="#-say-hello">Contact</a>
</p>

## 🟢 Live in production

| | What it does | Built with |
|---|---|---|
| **[Hakiki](https://hakiki.aimsoftwares.com)** | Consent-first identity and business verification (KYC/KYB) for Tanzania. Verification lifecycle, risk scoring, review cases, webhooks, append-only audit trail. | `Rust` `Axum` `SQLx` `PostgreSQL` |
| **[CRAV](https://crav.aimsoftwares.com)** | Services marketplace. Provider categories and ratings, bookings, end-to-end encrypted messages between clients and providers. | `Bun` `Elysia` `PostgreSQL` `Stripe` |
| **[Leave Management ERP](https://erp.aimsoftwares.com)** | Multi-tenant HR platform. Organisations, roles and permission groups, leave requests, approval workflows with an audit log. | `Rust` `Actix Web` `PostgreSQL` |
| **[Overseer](https://overseer.aimsoftwares.com)** | Local AI operator. Visual workflow orchestration, multi-agent design, embedded Python for tool binding, an agentic browser runtime. | `Rust` `TypeScript` |

## 🔧 Merged upstream

Seven pull requests merged into projects I did not start.

| Project | What I fixed | PRs |
|---|---|---|
| **[supabase/etl](https://github.com/supabase/etl)**<br>Postgres logical replication | Limited the parent primary-key fallback to declarative partitions, and pinned the keyless partitioned-root decode failure in a regression test. | [#1117](https://github.com/supabase/etl/pull/1117) · [#1119](https://github.com/supabase/etl/pull/1119) |
| **[richiemcilroy/Tov](https://github.com/richiemcilroy/Tov)**<br>TypeScript-shaped language, native binaries | Four fixes to the npm and Bun compatibility layer, including error propagation across the JS to native boundary. | [#66](https://github.com/richiemcilroy/Tov/pull/66) · [#78](https://github.com/richiemcilroy/Tov/pull/78) · [#82](https://github.com/richiemcilroy/Tov/pull/82) · [#83](https://github.com/richiemcilroy/Tov/pull/83) |
| **[bendlang/bend](https://github.com/bendlang/bend)**<br>Massively parallel language | The JS IO channel now drains from a ring buffer instead of buffering without bound. | [#1851](https://github.com/bendlang/bend/pull/1851) |

## 👀 In review right now

- **supabase/etl [#1351](https://github.com/supabase/etl/pull/1351)**: reject keyless partitioned roots whose leaves carry their own primary key, instead of crashing the pipeline.
- **richiemcilroy/Tov [#89](https://github.com/richiemcilroy/Tov/pull/89)**: the TLS session cache key was cut off for long hostnames, so an unverified session could be resumed by a verifying fetch. The key is now a SHA-256 digest of the full origin and trust settings.

## ⚙️ Systems work

**ForgeGuard**: a high-availability controller for CI/CD failover between GitHub Actions and Gitea Actions. It answers one question and enforces the answer: *which CI provider may deploy to production right now?* Feature complete, with 248 tests that need no cluster. It has not run against a real outage yet, and its README says so.

```mermaid
flowchart LR
    P[git push] --> GH[GitHub]
    P --> GT[Gitea]
    C{{Controller<br/>outside both CIs}} -. probes .-> GH
    C -. probes .-> GT
    C ==>|holds| L[(Kubernetes Lease)]
    GH --> G[Deployment gate]
    GT --> G
    L -->|fences| G
    G -->|only the lease holder| D[Production]
```

**Infrastructure**: S3-compatible PostgreSQL backups with dynamic scheduling, recovery workflows and Slack alerts. CI/CD, monitoring and Linux hardening on self-managed servers.

## 🛠 Stack

`Rust` `Axum` `Actix` `tonic / gRPC` `PostgreSQL` `SQLx` `Kubernetes` `Docker` `Nginx` `TypeScript` `Bun` `Linux`

## 📬 Say hello

Open to fully remote backend, platform and infrastructure roles, worldwide. Based in Dar es Salaam (UTC+3), so working hours overlap Europe fully and the US in the morning.

Reach me here on GitHub: open an issue or discussion on any repo of mine, or follow [@Revaycolizer](https://github.com/Revaycolizer).
