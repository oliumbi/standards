# Open work

Portfolio-level findings and owner decisions for the handbook/project map. Repo-local follow-ups live in each repo's `documentation/work/`.

## Decisions and alignment

- [ ] **Design publishing/versioning** (decided 2026-12-23: tagged releases + exported artifact; export script implemented): `design` now has `npm run export-artifacts` (`dist/design.oliumbi-vX.Y.Z/` + deterministic sha256 manifest, tested); remaining: create `vX.Y.Z` tags/release workflow, make `web`/`study`/`cv` consume/pin version/checksum (study/cv local parity checks pass; web inline token parity missing).
- [ ] **Canonical ADR/decision home**: accepted ADRs and the migration plan still live in `apps/assessment/`; `platform`, `web` and `infrastructure` link there via `../apps/...`. Copy/move canonical decisions and the global index to owning repos/`standards` before `apps` is archived; do not edit `apps` just for this during alignment.
- [ ] **Governance/status truth**: `apps/assessment` and the migration plan headers still describe `web`/`infrastructure` as placeholders and phase gates lag implementation; update them only when `apps` is next touched, or capture the decisions here in the meantime.
- [ ] **Implement remaining accepted technical directions** (decisions recorded in `decisions.md`; repo-local tasks in each repo's registers): DB migrator/runtime role split, actuator default, central web response validation, web rate-limit error code/UX, platform app-level rate-limit filter, platform request-ID logging, compose-backed default verification (`infrastructure/scripts/verify.mjs`, full + fast, incl. generated client freshness and design token parity), design export-artifacts script/release workflow, web token parity, production-copy V012→V017 migration/role verification, a disposable-target archive restore drill, OpenAPI structural breaking-change check (`infrastructure/scripts/openapi-compat.mjs`, 10 tests, workspace-check/verify) and seeded-browser Studio login/logout E2E are implemented/verified; remaining: explicit base-SHA wiring in platform PR CI, production Ansible/vault role provisioning, from-zero-host restore acceptance (Caddy DNS-01/TLS, production identity/WireGuard pull, fresh backup, deploy migration gate), edge/Caddy browser limits + trusted forwarding, observability alerts/runbooks/retention metrics, public browser form/upload/CSRF E2E, release pairing, first design release tag + consumer pinning to published artifact, licensing/repo follow-through.
- [ ] **`standards` role/name**: keep `standards` for now; revisit later whether it should be renamed or split as the portfolio map grows.

## Portfolio map upkeep

- [ ] Keep the actual repo map, lifecycle status (live production/cutover/archive), documentation exceptions and verification matrix current as the basics land.
- [ ] `study` identity pass: product/site copy, domain, mark, links and storage keys still say `fhnw.oliumbi`; coordinate with `design` and record the rename decision.
- [ ] `apps` remains live production until cutover; do not move it to archive in the map before then.
