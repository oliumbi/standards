# Standards decisions

- Standards are guidelines first; tooling should help projects comply without becoming restrictive.
- Every repo keeps `README.md`, `AGENTS.md` and `documentation/` with decisions, design, features, operations and assumptions.
- Contracts are explicit and versioned: OpenAPI/error codes, templates, image/env manifest, asset URLs and design tokens when exported.
- Verification commands are exact per repo; skipped suites are never silently accepted.
- Release tags are immutable `vMAJOR.MINOR.PATCH`, not date tags; platform API versions (`/api/v1`) are independent.
- Secrets never enter source, docs, logs or generated artifacts; production data never enters dev fixtures.
- Design stays independent guidance, not a forced universal component library.
