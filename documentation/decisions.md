# Standards decisions

- Standards are guidelines first; tooling should help projects comply without being restrictive.
- Portfolio map (2026-12-23): all projects are part of the OliUmbi umbrella, but not every project relates to every other. Projects use `platform` or `infrastructure` only when they have a real need; `study` and `cv` are independent local/personal projects. `brawl` (added 2026-12-25) is an independent private/all-rights local-only couch game experiment (Godot 4.8 + GDScript, code-generated assets, 2–3 players on one screen); it uses neither `platform` nor `infrastructure`.
- Naming: `fhnw` becomes `study`; `standards` stays `standards` for now (its exact role/name can be revisited later). `apps` is live production until cutover, not an archive yet.
- Every repo uses `README.md`, `AGENTS.md` and a `documentation/` folder with `documentation/README.md`; `design`, `study` and `cv` were migrated from `docs/` to `documentation/`.
- Licensing: MIT for `platform`, `web`, `infrastructure`, `standards`, `design`, with third-party/font notices; `study`, `cv` and `brawl` remain private/all-rights with their content exceptions.
- `infrastructure` is the workspace owner: local compose/bootstrap, cross-repo contract parity checks, browser E2E harness and release pairing; it contains no product code. `standards` stays documentation/templates and does not become a workspace repo.
- Contracts are explicit and versioned: OpenAPI/error codes, templates, image/env manifest, asset URLs and design tokens/artifacts when exported.
- Verification commands are exact per repo; skipped suites are never silently accepted.
- Release tags are immutable `vMAJOR.MINOR.PATCH`, not date tags; platform API versions (`/api/v1`) are independent.
- Secrets never enter source, docs, logs or generated artifacts; production data never enters dev fixtures.
- Design stays independent guidance, not a forced universal component library.
- Database roles (2026-12-23): platform splits migrator/DDL and runtime DML-only roles; read-only monitoring stays a separate deployment exception; legacy site roles/RLS are retired in schema cleanup.
- Validation boundary (2026-12-23): web runtime-validates all platform responses consistently; platform remains authoritative for domain rules and stable error codes; mandatory generic fallback.
- Rate limits/edge (2026-12-23): edge/Caddy/web enforce browser client-IP limits; platform enforces app-level limits for public APIs/login and returns a distinct rate-limit error code; actuator defaults to `health` only, Prometheus is opt-in on the private monitoring network.
- Observability baseline (2026-12-23): structured request/error logs with request IDs (no secrets/PII), restricted health/metrics, and alerts for platform down/5xx, worker/queue stuck, backup stale, retention failure and disk/media usage.
- Verification (2026-12-23): compose-backed default checks for integration/browser verification with an explicit fast mode; skipped suites must stay visible; CI runs the full stack smoke.
- Design publishing (2026-12-23): design.oliumbi publishes tagged releases (`vX.Y.Z`) and an exported tokens/fonts/identity artifact; consumers pin version/checksum and run parity checks.
