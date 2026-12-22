# AGENTS.md

Read the workspace map and this repo’s README/docs before editing.

## Scope

What this repo owns; what belongs in another repo.

## Rules

- One work package per branch/worktree; do not edit other packages or uncommitted user changes.
- No secrets in source/docs/logs; no production data in dev.
- Respect contracts/versioning; generated files are not hand-edited.
- Schema/DB/domain/template/session ownership per workspace rules (where applicable).
- Release tags use `vMAJOR.MINOR.PATCH`, never date tags.
- Verification commands: <exact commands>.
- Keep `documentation/` current (decisions, design, features, operations/contracts); record decisions/work/follow-ups there; no TODO/FIXME markers.
- Stop and propose when a contract/security/auth decision is unresolved.
