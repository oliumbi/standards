# Standards / handbook

Lightweight conventions and templates for OliUmbi projects. Guidelines first; tools should help projects stay consistent without being restrictive.

All repositories under the OliUmbi umbrella are portfolio projects, but they are not all connected to each other. Projects pull in `platform` or `infrastructure` only when they have a real runtime/deployment need; personal projects stay independent and use `design`/`standards` guidance.

## Project map

| Layer | Projects | Purpose / current state |
| --- | --- | --- |
| Foundations | `design`, `standards` | Design language, tokens/docs, identity, reference site; portfolio conventions, templates, map and verification baseline |
| Platform | `platform`, `web` | Shared backend/API and domain/data ownership (`platform`); thin TanStack SSR/BFF public sites and Studio (`web`) |
| Operations & workspace | `infrastructure` | Hosts, deployment, Caddy, monitoring, backups, secrets, environment manifest; also the workspace entry point for bootstrap, local compose, cross-repo contract/parity checks, browser E2E harness and release pairing (no product code) |
| Products | `apps`, `study`, `cv` | `apps` is the live production system (five sites + three Java services + schema) until the split cutover, then archive; `study` (renamed from `fhnw`; site identity rename pending) is a personal/local exam-prep study tool; `cv` is a private/local-only CV and cover-letter generator |
| Side quest | `brawl` | private/all-rights, local-only couch brawl experiment (Godot 4.8 + GDScript, code-generated assets; 2–3 players on one screen); independent of `platform`/`infrastructure` |
| Archive | `legacy`, `apps` after cutover | Read-only historical reference after retirement |

`apps` is still live production at `2026.12.21.3` / V017 and is not edited as part of split alignment; `legacy/` is reference only. `study`, `cv` and `brawl` are independent local/personal projects: they do not use `platform` or production `infrastructure` deployments unless a real multi-machine/client need appears.

## Repository map

- `standards` — this repo: portfolio map, templates, agent/verification/release/security rules, global decisions index.
- `design` — design language, tokens/docs, identity, reference site (`documentation/` for docs).
- `platform` — shared backend/API, database/migrations, domain logic, templates, assets, messaging, notifications, cleanup jobs.
- `web` — TanStack public sites + Studio, SSR/BFF, UI, translations, static/legal pages, degraded mode.
- `infrastructure` — workspace entry point and operations: local compose/bootstrap, cross-repo contract/E2E harness, release pairing; hosts/deployment/Caddy/monitoring/backups/secrets/environment manifest.
- `study` (formerly `fhnw`) — independent personal study tool.
- `cv` — private personal/local CV tool.
- `brawl` — private/all-rights, local-only couch brawl experiment (Godot 4.8, 2–3 players on one screen); independent side quest.
- `apps`, `legacy` — live production legacy monolith and historical reference (not edited during alignment).

## Local workspace

`infrastructure` is the workspace entry point. Run the local stack from its checkout:

```sh
cp .env.local.example .env.local
docker compose -f compose.local.yaml --env-file .env.local up -d --build
```

The workspace currently builds sibling checkouts (`../platform`, `../web`) and expects the repos side by side until infrastructure grows bootstrap/cross-repo scripts. Platform API/health: <http://localhost:8080>, Studio: 8000, public sites: 8001–8004, Mailpit UI: 8025. Each repo keeps its own README, `AGENTS.md`, `documentation/` folder (indexed by `documentation/README.md`) and verification commands.

## Minimal conventions

- Every repo has a nearby `README.md`, `AGENTS.md` and `documentation/` folder using that exact name, indexed by `documentation/README.md`; decisions, design, features, operations/contracts, assumptions and work registers live there (`documentation/work/open-work.md`, `documentation/work/tech-debt.md` or equivalent). `design`, `study` and `cv` were migrated to `documentation/`; `brawl` uses the same shape from its first commit.
- `standards` is the canonical portfolio map, global decision index and verification baseline; per-repo `AGENTS.md`/READMEs keep repo-specific rules and link here instead of duplicating the whole handbook.
- Verification commands in `AGENTS.md`/`README.md` are exact; `standards/verification.md` lists the workspace baseline. Skipped suites are not silently accepted.
- Contracts are explicit and versioned: API/OpenAPI, error/validation codes, templates, image/env contract, asset URLs, design tokens/artifacts when exported.
- Licensing: `platform`, `web`, `infrastructure`, `standards` and `design` are MIT (include third-party/font notices); `study`, `cv` and `brawl` remain private/all-rights, and personal or third-party content (for example study source PDFs, CV working files, brawl game code/assets) is never implied to be MIT.
- Secrets never enter source, docs, logs or generated artifacts; production data never enters dev fixtures.
- Cross-repo changes use explicit work packages; generated files are never hand-edited. Cross-repo bootstrap, contract parity, E2E and release pairing are owned by `infrastructure`.
- Release tags are immutable `vMAJOR.MINOR.PATCH` (major.minor.bugfix), not date tags; deployment pins exact image tags and records the deployed manifest/rollback target.
- Platform API versions (`/api/v1`) are independent of image release tags.

## Guides and templates

- [AGENTS.md](AGENTS.md) — workspace/agent rules.
- [verification.md](verification.md) — per-repo verification and contract checks.
- [documentation/README.md](documentation/README.md) — standards repo docs.
- [documentation/work/open-work.md](documentation/work/open-work.md) — portfolio-level open work.
- [templates/repo-README.md](templates/repo-README.md) — minimal repo README.
- [templates/repo-AGENTS.md](templates/repo-AGENTS.md) — minimal repo agent guide.
- [templates/repo-documentation-README.md](templates/repo-documentation-README.md) — minimal `documentation/` index.
