# Verification

Each repo documents exact commands; CI runs the same gates. A change is done when the checks covering it pass and skipped suites are not silently accepted.

| Repo/change | Baseline checks |
| --- | --- |
| `web` | `pnpm check`; `pnpm typecheck` (runs `pnpm generate` + workspace/test type checks); `pnpm test`; `pnpm build`; generated client freshness (`pnpm --filter @oliumbi/platform-client generate` then clean diff); contract/E2E checks as agreed |
| `platform` | `.\mvnw.cmd clean test` (compile, Spotless format check, Checkstyle, PMD, Spring Modulith verification, module table ownership fitness, OpenAPI drift gate, integration tests on fresh PostgreSQL/Flyway from zero, JaCoCo report); set `PLATFORM_TEST_JDBC_URL`/`PLATFORM_TEST_DATABASE_USER`/`PLATFORM_TEST_DATABASE_PASSWORD`; CI uses PostgreSQL 18 and fails if integration suites skip; OpenAPI check-in/client contract checks; mutation testing via `.\mvnw.cmd org.pitest:pitest-maven:mutationCoverage` (periodic/local, not CI gate); current baseline ~355 tests / ~95% line / ~80% branch (see `platform/documentation/quality-review.md`) |
| `infrastructure` | `docker compose -f compose.local.yaml --env-file .env.local config`; later Quadlet generation, Ansible syntax, Caddy/monitoring config validation, deploy rehearsal/rollback checks |
| `design` | docs/link checks, token/reference checks as defined when exports exist |
| `standards` | link/format checks; templates remain minimal |

Contract checks for the platform/web boundary:

- checked-in OpenAPI diff/breaking-change check and generated client freshness,
- error/validation code tests, mandatory unknown-code fallback,
- template version/rendering/snapshot tests,
- session/token/cookie/CSRF/logout/revocation tests,
- asset/document URL/cache/usage/delete tests,
- platform-down/slow degraded-mode tests,
- parity/concurrency/idempotency tests per migrated slice.

Cross-repo E2E/contract harness lives in the workspace/integration entry point. Restore drill is required before database cutover/schema cleanup.
