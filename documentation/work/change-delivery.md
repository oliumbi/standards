# How and when changes are delivered

This is the portfolio-level delivery cadence for `platform`, `web` and
`infrastructure`. Cutover sequencing is detailed in
`../../../infrastructure/documentation/runbooks/cutover.md`.

## Change classes

- **Cutover blockers:** bug, security, restore/cutover or infrastructure
  extraction fixes needed before production cutover.
- **Platform/domain changes:** new or changed domain rules, API endpoints,
  persistence or migrations. Additive migrations and backward-compatible API
  changes are the default.
- **Web/UI changes:** site presentation, Studio flows, translations and client
  mapping; consume the checked-in OpenAPI contract and generated client.
- **Infrastructure changes:** workspace/config/scripts/deployment, monitoring,
  backups, roles and release pairing; never product code.
- **Schema redesign/consolidation:** separate post-cutover project
  (`../../../platform/documentation/work/schema-evolution.md`), not mixed into
  normal feature releases.

## Now through cutover

- Decided 2026-12-25: freeze new feature scope; only cutover blockers and
  explicitly approved changes land.
- Cutover blockers are live SMTP/Mailpit worker verification and public
  form/upload/CSRF browser checks, plus the infrastructure/restore/role gates
  in `infrastructure/documentation/runbooks/cutover.md`. Local browser/Mailpit
  worker delivery, public forms, Studio upload and CSRF 403 checks now pass
  (`infrastructure/scripts/browser-smoke.mjs`); production extraction and release
  manifests/publish workflows are in place. Test-server rehearsal with
  DNS-01/TLS, restored backup, real SMTP provider, fresh backup and the exact
  window remain host execution gates. Template registry/preview, notification
  templates, campaign parity, validation parity, field-error mapping and audit
  labels are accepted post-cutover debt.
- Cutover is rehearsed on the test server and finally deployed on the same
  production host during a short maintenance/write-freeze window.
- Every change still passes the relevant repo gates; shared/runtime changes use
  the compose-backed workspace verification before handoff.
- Keep `apps` untouched as the live rollback target.
- Record scope/parity decisions in repo work registers rather than adding new
  unplanned feature work.

## After cutover

- Resume normal small feature releases after a short cutover stabilization
  window (decided 2026-12-25).
- Use one small change/work package at a time, with the owning repo updating
  docs and tests together.
- For a platform-affecting feature:
  1. record the work item and any decision in `platform`/`standards`;
  2. add domain/API/migration work in `platform` (additive Flyway migration if
     schema-affecting), regenerate/check OpenAPI and sync the web client copy;
  3. implement web mappings/UI/translations and tests;
  4. run `pnpm check`, `pnpm typecheck`, `pnpm test`, `pnpm build` in `web` and
     `.\mvnw.cmd clean test` in `platform`; use
     `infrastructure/scripts/verify.mjs` (fast while iterating, full before
     deployment/shared changes);
  5. publish immutable `vMAJOR.MINOR.PATCH` tags for every changed image
     (platform/web/infrastructure publish workflows build after CI), update
     `infrastructure/environments/<env>.json`, run
     `node infrastructure/scripts/release.mjs check`, then deploy with Ansible
     (previous manifest recorded for rollback).
- Breaking API changes need an explicit versioning/migration decision (for
  example a new `/api/v2` or coordinated deprecation window); do not silently
  break consumers.
- Schema cleanup/redesign is scheduled separately after cutover stability and
  uses expand-migrate-contract with restored-copy rehearsals.
- Infrastructure changes that affect deployment routes, roles, backups or
  monitoring are released with pinned config/image versions and a rollback note.

## Verification expectations

- `platform`: Maven suite with PostgreSQL integration tests, Spotless,
  Checkstyle, PMD, Modulith, module ownership and OpenAPI drift checks.
- `web`: typecheck, Biome, unit/contract tests, generated-client freshness and
  token parity; full browser smoke belongs to the workspace gate.
- Workspace: `node infrastructure/scripts/verify.mjs` full is the default
  before shared/deployment changes; `--fast` is an explicit no-Docker local
  iteration mode and skipped integration suites stay visible.
