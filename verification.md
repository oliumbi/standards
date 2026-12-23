# Verification

Each repo documents exact commands; CI runs the same gates when present. A change is done when the checks covering it pass and skipped suites are not silently accepted.

| Repo/change | Baseline checks |
| --- | --- |
| `web` | `pnpm check`; `pnpm check:design-tokens` (Studio/Oliumbi dark semantic color tokens vs sibling design tokens, run in workspace verify); `pnpm typecheck` (runs `pnpm generate` + workspace/test type checks); `pnpm test`; `pnpm build`; generated client freshness (`pnpm generate` + unchanged `schema.d.ts` checked by `infrastructure/scripts/verify.mjs` and web CI); workspace OpenAPI copy parity via `infrastructure/scripts/workspace-check.mjs`; runtime response validation implemented centrally in `@oliumbi/platform-client/src/validate.ts`; rate-limit error code/UX implemented (`rate-limited`, 429/`rate.limited`) |
| `platform` | `.\mvnw.cmd clean test` (compile, Spotless format check, Checkstyle, PMD, Spring Modulith verification, module table ownership fitness, OpenAPI drift gate, integration tests on fresh PostgreSQL/Flyway from zero, JaCoCo report); set `PLATFORM_TEST_JDBC_URL`/`PLATFORM_TEST_DATABASE_USER`/`PLATFORM_TEST_DATABASE_PASSWORD`; CI uses PostgreSQL 18 and fails if integration suites skip; runtime DB role is DML-only, migration uses `PLATFORM_MIGRATION_DATABASE_USER`; local compose provisions both roles (`platform-migrate` + `platform-roles`); OpenAPI check-in/client contract checks; mutation testing via `.\mvnw.cmd org.pitest:pitest-maven:mutationCoverage` (periodic/local, not CI gate); current baseline ~363 tests / ~95% line / ~79% branch (see `platform/documentation/quality-review.md`) |
| `infrastructure` | `node scripts/bootstrap.mjs` (sibling check/bootstrap, `.env.local`); `node scripts/workspace-check.mjs` (sibling checkouts, docs/licensing basics, platform/web OpenAPI mirror parity + structural compatibility check, generated-types presence, compose config); `node --test scripts/openapi-compat.test.mjs` (10 cases); `node scripts/verify.mjs` full (compose build/boot, HTTP/browser smoke incl. Studio CSRF/login checks, seeded smoke-admin login/dashboard/cookie → logout flow, degraded-mode browser smoke with platform stopped, web `pnpm generate` freshness + check/test, design/web/study/cv token parity, platform Maven suite on disposable PostgreSQL; 363 tests / 0 skipped verified locally) and `--fast` (no Docker); CI `stack-smoke` job checks out platform/web/design siblings and runs `verify.mjs`; archive restore drill on disposable target verified (backup checksums, row/media reconciliation, V012→V017 migration, split roles, API/image/write + headless-browser Studio login/site content; see `infrastructure/documentation/runbooks/restore.md`); still to add: explicit base-SHA OpenAPI gate in platform PR CI, from-zero-host restore acceptance (Caddy/DNS-01/TLS, production identity/WireGuard, fresh backup), public browser form/upload/CSRF E2E, release pairing, Quadlet generation, Ansible syntax, Caddy/monitoring config validation, deploy rehearsal/rollback checks |
| `design` | `npm run check` (static links/tokens/contrast/measure checks, Node unit tests, headless Chrome E2E; set `CHROME_PATH` if needed); `npm test` for unit only; `npm run export-artifacts` writes `dist/design.oliumbi-vX.Y.Z/` with deterministic sha256 `manifest.json`; `.github/workflows/release.yml` publishes the artifact tarball on `v*` tags; first tag and consumer adoption remain open |
| `study` (formerly `fhnw`) | `npm run check` (validation, build, static checks, unit tests, headless Chrome E2E); `npm run check:tokens` compares copied tokens with sibling `../design/tokens` (currently passing); no CI workflow yet |
| `cv` | `npm run typecheck`; `npm run build`; `npm run check:tokens` (compares `src/tokens.css` with sibling `../design/tokens`, passing); manual headless-browser print/one-A4-page check per README; no automated test suite or CI by accepted scope |
| `standards` | link/format checks and template consistency (no CI workflow yet; templates remain minimal) |

Contract checks for the platform/web boundary (owned by the `infrastructure` workspace harness):

- OpenAPI spec copy parity between `platform` and `web`, and a breaking-change diff against the base branch,
- generated client freshness,
- error/validation code tests, mandatory unknown-code fallback,
- template version/rendering/snapshot tests,
- session/token/cookie/CSRF/logout/revocation tests,
- asset/document URL/cache/usage/delete tests,
- platform-down/slow degraded-mode tests,
- parity/concurrency/idempotency tests per migrated slice.

Restore drill is required before database cutover/schema cleanup. The archive restore path has disposable-target drill evidence (`infrastructure/documentation/runbooks/restore.md`); full from-zero-host acceptance (Caddy/DNS-01/TLS, production identity/WireGuard pull, fresh backup, deploy migration gate) is still required. See [documentation/work/open-work.md](documentation/work/open-work.md) for current gaps.
