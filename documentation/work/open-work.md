# Open work

Portfolio-level findings and owner decisions for the handbook/project map. Repo-local follow-ups live in each repo's `documentation/work/`.

## Decisions and alignment

- [ ] **Design publishing/versioning** (decided 2026-12-23: tagged releases + exported artifact): implement design `vX.Y.Z` tags and tokens/fonts/identity export artifact; make `web`/`study`/`cv` consume/pin version/checksum and run parity checks (`study`/`cv` local parity already passing; `web` inline token parity still missing).
- [ ] **Canonical ADR/decision home**: accepted ADRs and the migration plan still live in `apps/assessment/`; `platform`, `web` and `infrastructure` link there via `../apps/...`. Copy/move canonical decisions and the global index to owning repos/`standards` before `apps` is archived; do not edit `apps` just for this during alignment.
- [ ] **Governance/status truth**: `apps/assessment` and the migration plan headers still describe `web`/`infrastructure` as placeholders and phase gates lag implementation; update them only when `apps` is next touched, or capture the decisions here in the meantime.
- [ ] **Implement remaining accepted technical directions** (decisions recorded in `decisions.md`; repo-local tasks in each repo's registers): DB migrator/runtime role split, actuator default, central web response validation, web rate-limit error code/UX and platform request-ID logging are implemented; remaining: production role provisioning verification, edge/Caddy limits + platform app-level limits, observability alerts/runbooks/retention metrics, compose-backed default verification script, image-build/browser-E2E/breaking-change/release-pairing workspace tooling in `infrastructure`, design export artifact + web token parity, licensing/repo follow-through.
- [ ] **`standards` role/name**: keep `standards` for now; revisit later whether it should be renamed or split as the portfolio map grows.

## Portfolio map upkeep

- [ ] Keep the actual repo map, lifecycle status (live production/cutover/archive), documentation exceptions and verification matrix current as the basics land.
- [ ] `study` identity pass: product/site copy, domain, mark, links and storage keys still say `fhnw.oliumbi`; coordinate with `design` and record the rename decision.
- [ ] `apps` remains live production until cutover; do not move it to archive in the map before then.
