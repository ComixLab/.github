# Contributing to ComixLab

Thanks for contributing to ComixLab! Every human contributor and AI coding agent must uphold these standards across all repositories.

## Workflow
1. Branch from `main` (squash merge only; head branches auto-delete on merge).
2. Use Conventional Commits in PR titles: `feat:`, `fix:`, `refactor:`, `chore:`, `adr:`, `docs:`.
3. For `ComixLab/platform`, read `AGENTS.md` first and run `make check` before opening a PR.

## Engineering Standards (HLD → LLD)
- **SOLID & Design Patterns:** Keep every module, class, and function single-purpose, extensible via typed Ports/interfaces, and free of tight vendor coupling.
- **DRY & Reusability:** Extract shared domain rules, validation, and utilities rather than copy-pasting across modules or apps.
- **File & Function Hygiene:** Keep files cohesive and functions short and readable (low cyclomatic complexity). Write clear docstrings and comments that explain *why* and key invariants.
- **Security by Default:** Enforce tenant scoping (`workspace_id`), schema validation, secret scanning, and least privilege on every change.

## Governance & Zero-Drift Documentation
- **Docs & README Sync:** Every PR that changes architecture, commands, config, folder structure, APIs, or behavior MUST update the corresponding `README.md`, `AGENTS.md`, and `docs/` in the same PR—documentation must never drift out of sync with code.
- **ADRs Required:** Before adding a dependency, changing a port interface, or altering pipeline stages, add an ADR in `docs/adr/NNNN-title.md`.
- **License Ledger:** Before adding any AI model, font, or system binary, verify commercial compatibility and record it in `docs/LICENSES.md`.

## Automated Gemini Review
- Runs automatically when a PR is opened, marked ready, or updated (docs/lockfile-only and very large PRs are skipped).
- `@gemini-cli /review` — fast review (forces a run even on skipped PRs). Comment on the PR as a maintainer.
- `@gemini-cli /review deep` — stronger, costlier Pro-model review for risky changes.
- Text after the command is passed as extra focus, e.g. `@gemini-cli /review deep focus on tenant isolation`.
- Review rules live in each repository's `GEMINI.md`; findings are advisory and must be verified against the code.
