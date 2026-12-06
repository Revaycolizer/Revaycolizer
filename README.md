### Albinus Lucas — backend & platform engineer

Rust · gRPC · PostgreSQL · Kubernetes. I build production backends and the infrastructure that keeps them up.
Dar es Salaam, Tanzania (UTC+3) — full overlap with European hours, mornings with the US.

**Merged upstream**

| Project | What I changed |
|---|---|
| [supabase/etl](https://github.com/supabase/etl) — Postgres logical replication in Rust | [#1117](https://github.com/supabase/etl/pull/1117) restrict the parent primary-key fallback to declarative partitions · [#1119](https://github.com/supabase/etl/pull/1119) pin the keyless partitioned root decode failure |
| [richiemcilroy/Tov](https://github.com/richiemcilroy/Tov) — TypeScript-shaped language, native binaries | [#66](https://github.com/richiemcilroy/Tov/pull/66) [#78](https://github.com/richiemcilroy/Tov/pull/78) [#82](https://github.com/richiemcilroy/Tov/pull/82) [#83](https://github.com/richiemcilroy/Tov/pull/83) npm/Bun compatibility layer: JS errors crossing the native boundary both ways |
| [bendlang/bend](https://github.com/bendlang/bend) — massively parallel language | [#1851](https://github.com/bendlang/bend/pull/1851) drain the JS IO channel buffer from a ring instead of buffering without bound |

**What I build**

- **[Sasaride](https://play.google.com/store/apps/details?id=co.tz.sasaride)** — ride-hailing platform. Rust backend (axum + tonic): gRPC streaming of driver locations, spatial routing, async push dispatch, pricing zones, wallet and refunds. Flutter app, Next.js ops dashboard.
- **ForgeGuard** — high-availability controller that keeps CI/CD running across GitHub Actions and Gitea Actions during outages. Leader election and fencing on Kubernetes Leases, no split-brain.
- **[Overseer](https://overseer.aimsoftwares.com)** — local AI operator: visual workflow orchestration, multi-agent design, in-app Python for tool binding and an agentic browser runtime.

**Open to** fully remote backend / platform / infrastructure roles worldwide — [albinuslucas@gmail.com](mailto:albinuslucas@gmail.com)

