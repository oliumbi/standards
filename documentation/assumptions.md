# Standards assumptions

- Standards are lightweight guidance, not a runtime or generated tooling suite.
- Repos may add repo-specific docs (for example `assumptions.md` or ADR folders) inside `documentation/`; the uniform basics are `README.md`, `AGENTS.md` and `documentation/README.md`.
- Verification commands live in each repo and are summarized in `verification.md`; production cutover/restore checks remain owner-gated.
- `infrastructure` is the workspace owner; `standards` remains deterministic documentation and templates.
- `study`, `cv` and `brawl` are private/all-rights exceptions under the MIT-code portfolio policy. `brawl` is an experiment and may stay small or be archived if it stops being fun; no deployment or workspace integration is implied.
