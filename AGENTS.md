# AGENTS.md

## Map

- `standards` — this repo: portfolio map, templates, conventions, global decisions index and verification baseline.
- `design` — design language, tokens/docs, identity, reference site.
- `platform` — shared backend/API, database, templates, assets, messaging, notifications, cleanup jobs.
- `web` — TanStack public sites + Studio, SSR/BFF, UI, translations, static/legal pages, degraded mode.
- `infrastructure` — workspace entry point (bootstrap, local compose, cross-repo contract/E2E harness, release pairing) plus hosts, deployment, Caddy, monitoring, backups, secrets and environment manifest.
- `apps` — live production monolith until split cutover, then archive; do not edit it during portfolio alignment.
- `study` (renamed from `fhnw`; site identity rename pending) — independent personal study tool.
- `cv` — private/local-only personal CV tool.
- `brawl` — private/all-rights, local-only couch brawl prototype (Godot 4.8 + GDScript, 2–3 players on one screen); independent side quest with no platform/infrastructure dependency.

All are OliUmbi portfolio projects, but they are not all connected to each other. Only add `platform`/`infrastructure` dependencies where a real runtime or deployment need exists.

## Rules

- Every repo has `README.md`, `AGENTS.md` and `documentation/` using that exact folder name, indexed by `documentation/README.md`; decisions, design, features, operations/contracts, assumptions and work registers live there.
- `standards` owns the canonical portfolio map, global decisions index, verification baseline and templates. Repo `AGENTS.md` files keep deltas and link here rather than duplicating the whole handbook.
- Do not edit another package's files or uncommitted user changes; do not run destructive git/DB commands. Keep `apps` untouched during alignment unless a production change is explicitly requested.
- No secrets in code/docs/logs; no production data in dev.
- `platform` owns database/schema/migrations/domain validation/templates/sessions; `web` owns visual/flow state, SSR, UI/validation/error translations, minimal caching and degraded UI.
- Browser → web → platform; no direct browser-to-platform calls for web pages; no DB/session/domain logic in `web`.
- Schema is frozen during the web/platform split; urgent schema changes require the approved exception rule.
- Platform error messages are English/developer-facing; web translates stable error codes; templates are versioned and platform-owned.
- Version contracts explicitly: breaking API changes need a new version; compatible additions/error-code fallback rules follow the contract. Cross-repo bootstrap, contract parity checks, browser E2E and release pairing live in `infrastructure`.
- Release tags use `vMAJOR.MINOR.PATCH`, never date tags.
- Licensing: MIT for `platform`, `web`, `infrastructure`, `standards`, `design` with third-party/font notices; `study`, `cv` and `brawl` remain private/all-rights with content exceptions.
- Verification commands are exact per repo; report failures; never hide skipped suites.
- Update docs/ADRs/work registers in the same change; record follow-ups instead of TODO markers.
- If a contract/security/auth decision is unresolved, stop and return a proposal.
