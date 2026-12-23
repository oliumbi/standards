# Standards decisions

- Standards are guidelines first; tooling should help projects comply without being restrictive.
- Portfolio map (2026-12-23): all projects are part of the OliUmbi umbrella, but not every project relates to every other. Projects use `platform` or `infrastructure` only when they have a real need; `study` and `cv` are independent local/personal projects.
- Naming: `fhnw` becomes `study`; `standards` stays `standards` for now (its exact role/name can be revisited later). `apps` is live production until cutover, not an archive yet.
- Every repo uses `README.md`, `AGENTS.md` and a `documentation/` folder with `documentation/README.md`; `design`, `study` and `cv` were migrated from `docs/` to `documentation/`.
- Licensing: MIT for `platform`, `web`, `infrastructure`, `standards`, `design`, with third-party/font notices; `study` and `cv` remain private/all-rights with their content exceptions.
- `infrastructure` is the workspace owner: local compose/bootstrap, cross-repo contract parity checks, browser E2E harness and release pairing; it contains no product code. `standards` stays documentation/templates and does not become a workspace repo.
- Contracts are explicit and versioned: OpenAPI/error codes, templates, image/env manifest, asset URLs and design tokens/artifacts when exported.
- Verification commands are exact per repo; skipped suites are never silently accepted.
- Release tags are immutable `vMAJOR.MINOR.PATCH`, not date tags; platform API versions (`/api/v1`) are independent.
- Secrets never enter source, docs, logs or generated artifacts; production data never enters dev fixtures.
- Design stays independent guidance, not a forced universal component library.
