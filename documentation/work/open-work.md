# Open work

Portfolio-level findings and owner decisions for the handbook/project map. Repo-local follow-ups live in each repo's `documentation/work/`.

## Decisions and alignment

- [ ] **Design publishing/versioning**: tokens/fonts/identity are copied or inlined into `web`, `study` and `cv` with no tags or export artifact; `study`'s token copy already differs from design v0.19 (`check-tokens.mjs` fails) and `web` inlines copies with no parity check. Decide on versioned artifacts and consumer parity checks.
- [ ] **Canonical ADR/decision home**: accepted ADRs and the migration plan still live in `apps/assessment/`; `platform`, `web` and `infrastructure` link there via `../apps/...`. Copy/move canonical decisions and the global index to owning repos/`standards` before `apps` is archived; do not edit `apps` just for this during alignment.
- [ ] **Governance/status truth**: `apps/assessment` and the migration plan headers still describe `web`/`infrastructure` as placeholders and phase gates lag implementation; update them only when `apps` is next touched, or capture the decisions here in the meantime.
- [ ] **Technical owner decisions still open** (tracked in repo registers): platform DB runtime/migration roles and RLS, rate limiting/edge security and actuator exposure, monitoring/logging baseline, boundary validation guarantee, test environment, image-build/browser-E2E/breaking-change/release-pairing workspace tooling in `infrastructure`, licensing follow-through and remaining per-repo findings.
- [ ] **`standards` role/name**: keep `standards` for now; revisit later whether it should be renamed or split as the portfolio map grows.

## Portfolio map upkeep

- [ ] Keep the actual repo map, lifecycle status (live production/cutover/archive), documentation exceptions and verification matrix current as the basics land.
- [ ] `study` identity pass: product/site copy, domain, mark, links and storage keys still say `fhnw.oliumbi`; coordinate with `design` and record the rename decision.
- [ ] `apps` remains live production until cutover; do not move it to archive in the map before then.
