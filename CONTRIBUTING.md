# Contributing to ComixLab

Thanks for contributing to ComixLab!

## Workflow
1. Fork or branch from `main` (squash merge only; head branches auto-delete on merge).
2. Use Conventional Commits in PR titles: `feat:`, `fix:`, `chore:`, `adr:`, `docs:`.
3. Keep changes scoped and ensure all required CI checks pass before requesting review.
4. For `ComixLab/platform`, read `AGENTS.md` first and run `make check` before opening a PR.

## Architecture & Governance
- Any new dependency, port interface change, or pipeline stage change requires an ADR in `docs/adr/NNNN-title.md`.
- Any new AI model, font, or system binary must be logged in `docs/LICENSES.md`.
