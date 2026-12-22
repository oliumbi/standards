# Standards / handbook

Lightweight conventions and templates for OliUmbi projects. Guidelines first; tools should help projects stay consistent without being restrictive.

## Project taxonomy

| Layer | Projects | Purpose |
| --- | --- | --- |
| Foundations | `design`, `standards` | Design language/tokens/docs/guidance; project taxonomy, templates and conventions |
| Platform | `platform`, `web` | Shared multi-project backend/API; thin TanStack SSR/BFF web apps and Studio |
| Operations | `infrastructure` | Hosts, deployment, Caddy, monitoring, backups, secrets, environment manifest |
| Products | `study`, `cv`, later `mobile` | Independent projects following standards/design; platform only on real multi-machine/client need |
| Archive | `apps`, `legacy` | Read-only historical reference after split/retirement |

## Repository map

- `standards` — this repo: taxonomy, templates, agent/verification/release rules.
- `design` — design language, tokens/docs, identity, reference site.
- `platform` — shared multi-project backend/API, database, templates, assets, messaging, notifications, cleanup jobs.
- `web` — TanStack public sites + Studio, SSR/BFF, UI, translations, static/legal pages, degraded mode.
- `infrastructure` — hosts, deployment, Caddy, monitoring, backups, secrets, environment manifest.
- `study`, `cv`, `mobile` — independent products consuming guidance (and platform API only when needed).

## Local workspace

The sibling repos `platform`, `web`, `infrastructure` and `standards` form the
workspace. One-command local stack:

```sh
cp infrastructure/.env.local.example infrastructure/.env.local
docker compose -f infrastructure/compose.local.yaml --env-file infrastructure/.env.local up -d --build
```

Platform API/health/docs: <http://localhost:8080>, Studio: 8000, public sites:
8001–8004, Mailpit UI: 8025. Each repo keeps its own README, `AGENTS.md`,
`documentation/` folder and verification commands.

## Minimal conventions

- Every repo has a nearby `README.md` (purpose, setup, commands, configuration, health/contracts), `AGENTS.md` (rules, map, verification) and a `documentation/` folder recording decisions, design, features, operations/contracts and assumptions (indexed by `documentation/README.md`).
- Verification commands in `AGENTS.md`/`README.md` are exact; `standards/verification.md` lists the workspace baseline.
- Decisions are recorded in the owning repo; cross-project directions have one global index (location open; likely here).
- Actionable work and structural debt live in work registers (`open-work`, `tech-debt`) or the repo's equivalent; no TODO/FIXME markers.
- Contracts are explicit and versioned: API/OpenAPI, error/validation codes, templates, image/env contract, asset URLs, design tokens when exported.
- Verification commands are exact and documented per repo; no silent skipped suites.
- Secrets never enter source, docs, logs or generated artifacts; production data never enters dev fixtures.
- Cross-repo changes use explicit work packages; generated files are never hand-edited.
- Release tags are immutable `vMAJOR.MINOR.PATCH` (major.minor.bugfix), not date tags; deployment pins exact image tags and records the deployed manifest/rollback target.
- Platform API versions (`/api/v1`) are independent of image release tags.

## Guides and templates

- [AGENTS.md](AGENTS.md) — workspace/agent rules.
- [verification.md](verification.md) — per-repo verification and contract checks.
- [documentation/README.md](documentation/README.md) — standards repo docs.
- [templates/repo-README.md](templates/repo-README.md) — minimal repo README.
- [templates/repo-AGENTS.md](templates/repo-AGENTS.md) — minimal repo agent guide.
- [templates/repo-documentation-README.md](templates/repo-documentation-README.md) — minimal `documentation/` index.
