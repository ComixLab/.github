## Summary
<!-- What does this PR change, why is it needed, and which PRD/ADR requirement does it satisfy? -->

## Type of Change
- [ ] `feat` (new feature)
- [ ] `fix` (bug fix)
- [ ] `refactor` (structural improvement, no behavior change)
- [ ] `chore` (tooling / CI / maintenance)
- [ ] `adr` (architecture decision record)
- [ ] `docs` (documentation / README sync)

## Engineering & Review Checklist (Mandatory)

### 1. Requirements & Architecture (HLD → LLD)
- [ ] Aligns with `PRD.md`, `TECHNICAL_DESIGN.md`, and `INFRASTRUCTURE.md`
- [ ] Respects hexagonal boundaries (`packages/core` & `packages/modules` have zero vendor SDK imports)
- [ ] ADR added in `docs/adr/` if introducing a dependency, port change, or pipeline stage change

### 2. Code Craft (SOLID, DRY & Maintainability)
- [ ] Follows **SOLID** principles and appropriate design patterns without over-engineering
- [ ] Follows **DRY** — shared logic is extracted into reusable helpers/components instead of duplicated
- [ ] Files and functions stay focused, cohesive, and concise (low cyclomatic complexity; clear single responsibility)
- [ ] Public interfaces/complex invariants have clear docstrings/comments explaining *why*, not restating obvious code

### 3. Security, Privacy & Testing
- [ ] No secrets, tokens, or raw user data committed or logged
- [ ] Multi-tenant queries filter by `workspace_id`; edits enforce optimistic locking (`base_revision_id`)
- [ ] Unit/contract tests added or updated; `make check` passes 100%
- [ ] `docs/LICENSES.md` updated if adding a model, font, or system binary

### 4. Documentation & README Sync (Zero-Drift Rule)
- [ ] All affected `README.md`, `AGENTS.md`, `docs/`, schemas, and examples are updated in this same PR (or confirmed still accurate)
- [ ] PR title follows Conventional Commits (`feat:`, `fix:`, `refactor:`, `chore:`, `adr:`, `docs:`)

<!-- Gemini review: comment `@gemini-cli /review` (fast) or `@gemini-cli /review deep` (stronger). See CONTRIBUTING.md. -->
