# tpt-convoy — TODO

Edge & Fleet Orchestrator. Phased build-out checklist derived from `spec.txt`.

## Phase 0 — Repo Scaffold & Conventions

- [ ] Init Cargo workspace: `crates/control-plane`, `crates/edge-agent`, `crates/mesh`, `crates/shared`
- [ ] Add `rust-toolchain.toml`, `rustfmt.toml`, `clippy.toml`
- [ ] Add `justfile` (`lint`, `test`, `build`, `dev`)
- [ ] Add `.github/workflows/ci.yml` calling `tpt-solutions/.github` reusable `ci-rust.yml`
- [ ] Wire issue templates, label sync, stale-bot per org `.github` convention
- [ ] Write `README.md` and promote `spec.txt` → `SPEC.md`
- [ ] Add `CHANGELOG.md` and `docs/` skeleton
- [ ] Set GitHub repo topics (`rust`, `tpt-solutions`, `service`)

## Phase 1 — Control Plane MVP + Single Edge Agent

- [ ] Axum/Actix-web API skeleton (health check, versioned routes)
- [ ] `tpt-keystone-db` connection via Postgres wire protocol (sqlx/tokio-postgres)
- [ ] Schema: fleet metadata, deployment history, telemetry tables
- [ ] Minimal internal auth/RBAC stub module (interface designed for later swap to `tpt-identity`)
- [ ] Edge agent daemon skeleton (Rust, static binary target for ARM/x86)
- [ ] Agent check-in / delta-update polling protocol (agent ↔ control plane)
- [ ] Embedded local state store in the agent (SQLite/DuckDB)
- [ ] Basic version rollout: push a version, agent applies it, reports status
- [ ] `tpt-synapse` client integration (`synapse-native-client` crate): broadcast deployment events, consume telemetry

## Phase 2 — Peer-to-Peer Mesh

- [ ] libp2p integration in edge agent (select gossip protocol)
- [ ] Binary delta packaging format
- [ ] Local peer discovery + delta-sharing without central download
- [ ] Bandwidth savings validation / mesh test harness

## Phase 3 — Offline-First Sync

- [ ] Local deployment queue when agent is offline
- [ ] Reconnection detection via `tpt-synapse`
- [ ] Queued-update replay/apply on reconnect
- [ ] Conflict handling (stale queued deployment vs newer rollout)

## Phase 4 — Fleet Health, Canary & Rollback

- [ ] Fleet health dashboard data API (for `tpt-appfront` "God-mode" view)
- [ ] Canary deployment strategy (percentage rollout, health-gated promotion)
- [ ] Instant rollback trigger + propagation to agents
- [ ] Aggregated telemetry views (fed by `tpt-keystone-db`)

## Follow-ups / Known Gaps

- [ ] Swap internal RBAC stub for real `tpt-identity` integration once that repo exists
- [ ] Coordinate with `tpt-appfront` team on dashboard API contract
- [ ] Revisit CI convention choice if org `.github` template changes
