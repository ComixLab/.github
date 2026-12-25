# ComixLab Organization Governance & Shared Workflows

This repository defines organization-wide community standards, PR/issue templates, and reusable GitHub Actions workflows shared across all **ComixLab** repositories.

## Contents

| Path | Purpose |
| --- | --- |
| `CODE_OF_CONDUCT.md` | Contributor Covenant conduct and reporting standards |
| `CONTRIBUTING.md` | SOLID, DRY, HLD → LLD, testing, and Zero-Drift Docs/README sync rules |
| `SECURITY.md` | Responsible vulnerability disclosure policy (`contact@comixlab.dpdns.org`) |
| `PULL_REQUEST_TEMPLATE.md` | Mandatory PR review checklist (architecture, SOLID/DRY, security, docs sync) |
| `ISSUE_TEMPLATE/bug_report.yml` | Structured bug report form |
| `ISSUE_TEMPLATE/feature_request.yml` | Structured feature request form |
| `.github/labeler.yml` | Path-based PR auto-label rules (`api`, `web`, `infra`, `docs`) |
| `.github/workflows/reusable-security.yml` | Reusable MIT Gitleaks CLI (`v8.30.0`), Semgrep (`1.99.0`), and Python (`uv` via `astral-sh/setup-uv` v10.4.2)/Node dependency audits; all jobs use `actions/checkout` v5.1.0 (Node 24) |
| `.github/workflows/reusable-labeler.yml` | Reusable PR path labeler (`actions/labeler`) |
| `.github/workflows/reusable-gemini-review.yml` | Reusable Gemini PR review (`run-gemini-cli`); triggered by PR open, new commits, or `@gemini-cli /review`; needs `GEMINI_API_KEY` secret; inputs `model` (automatic runs, default `gemini-3.8-flash`), `deep_model` (`@gemini-cli /review deep`, default `gemini-3.1-pro-preview`), `max_auto_changed_lines` (default 3000); automatic runs skip docs/lockfile-only and oversized PRs, comment `@gemini-cli /review` to force; rules come from each repo's `GEMINI.md` |
| `.github/workflows/gemini-review.yml` | Comment-only trigger (`@gemini-cli /review deep`) so this repo's own PRs can get a deep review from the reusable workflow |
| `.github/workflows/gemini-config-sync.yml` | Fails PRs where `.gemini/styleguide.md` differs from `GEMINI.md` |
| `GEMINI.md` | Review rules for this repo |
| `.gemini/` | Gemini Code Assist app config: `styleguide.md` (mirror of `GEMINI.md`) + `config.yaml` |

## Security & Supply-Chain Policy
- Every third-party GitHub Action in this repository is pinned to a verified full 40-character commit SHA.
- Secret scanning and push protection are enabled org-wide on public repositories.
- Any change to workflows, templates, or governance policies must update this `README.md` in the same PR.

## Adopting Gemini Review in a Repo
Automatic reviews come from the free [Gemini Code Assist](https://github.com/apps/gemini-code-assist) GitHub app (install it on the repo, add `.gemini/styleguide.md` + `.gemini/config.yaml`; 33 PR reviews/day on the free tier). The steps below add the optional on-demand deep review; the caller should trigger only on `issue_comment`.
1. Add secret `GEMINI_API_KEY` (repo or org level).
2. Add `.github/workflows/gemini-review.yml` calling `ComixLab/.github/.github/workflows/reusable-gemini-review.yml@main` with `secrets: GEMINI_API_KEY` and job permissions `contents: read`, `issues: write`, `pull-requests: write`.
3. Add a repo-specific `GEMINI.md` with review rules, and gitignore `.gemini/context.json`, `.gemini/telemetry.log`, `gha-creds-*.json`.
4. (Optional) Override `model`, `deep_model`, or `max_auto_changed_lines` via `with:` on the job. Cost model: automatic runs use the cheaper `model`; `@gemini-cli /review` forces a review with it, and `@gemini-cli /review deep` uses `deep_model`. A listed model id can still 404 for new keys.
