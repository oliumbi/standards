# Open work

Portfolio-level findings and owner decisions for the handbook/project map. Repo-local follow-ups live in each repo's `documentation/work/`.

## Decisions and alignment

- [ ] **Design publishing/versioning** (decided 2026-12-23: tagged releases + exported artifact): `design` has `export-artifacts`, release workflow and local `v0.19.0` tag; `web`, `study` and `cv` pin `v0.19.0` sha256 checksums in `design.lock.json` and verify copies/upstream pins (`web` inline token check included); remaining: push `v0.19.0` to publish the GitHub release artifact and decide whether consumers fetch the release tarball instead of verified vendored copies.
- [ ] **Canonical ADR/decision home**: accepted ADRs and the migration plan still live in `apps/assessment/`; `platform`, `web` and `infrastructure` link there via `../apps/...`. Copy/move canonical decisions and the global index to owning repos/`standards` before `apps` is archived; do not edit `apps` just for this during alignment.
- [ ] **Governance/status truth**: `apps/assessment` and the migration plan headers still describe `web`/`infrastructure` as placeholders and phase gates lag implementation; update them only when `apps` is next touched, or capture the decisions here in the meantime.
- [ ] **Implement remaining accepted technical directions** (decisions recorded in `decisions.md`; repo-local tasks in each repo's registers): DB migrator/runtime role split, actuator default, central web response validation, web rate-limit error code/UX, platform app-level rate-limit filter, platform request-ID logging, compose-backed default verification (`infrastructure/scripts/verify.mjs`, full + fast, incl. generated client freshness and design token parity), design export-artifacts script/release workflow, local `v0.19.0` design tag, design.lock.json consumer pins (`web`/`study`/`cv`) + token parity, production-copy V012→V017 migration/role verification, test-host archive restore drill, production-backup offline drill on a disposable local target (production stayed online; only approved backup ran), OpenAPI structural breaking-change check (`infrastructure/scripts/openapi-compat.mjs`, 10 tests, workspace-check/verify), seeded-browser Studio login/logout E2E and platform retention freshness/failure metrics are implemented/verified; remaining: explicit base-SHA wiring in platform PR CI, pushing design `v0.19.0` to publish its release artifact, production Ansible/vault role provisioning, from-zero-host restore acceptance (Caddy DNS-01/TLS, fresh backup, deploy migration gate), edge/Caddy browser limits + trusted forwarding, observability alerts/runbooks extraction, public browser form/upload/CSRF E2E, release pairing, licensing/repo follow-through.
- [ ] **`standards` role/name**: keep `standards` for now; revisit later whether it should be renamed or split as the portfolio map grows.

## Portfolio map upkeep

- [ ] Keep the actual repo map, lifecycle status (live production/cutover/archive), documentation exceptions and verification matrix current as the basics land.
- [ ] `study` identity pass: product/site copy, domain, mark, links and storage keys still say `fhnw.oliumbi`; coordinate with `design` and record the rename decision.
- [ ] `apps` remains live production until cutover; do not move it to archive in the map before then.
