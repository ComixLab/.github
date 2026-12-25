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
| `.github/workflows/reusable-security.yml` | Reusable MIT Gitleaks CLI (`v8.30.0`), Semgrep (`1.99.0`), and Python/Node dependency audits; all jobs use `actions/checkout` v5.1.0 (Node 24) |
| `.github/workflows/reusable-labeler.yml` | Reusable PR path labeler (`actions/labeler`) |

## Security & Supply-Chain Policy
- Every third-party GitHub Action in this repository is pinned to a verified full 40-character commit SHA.
- Secret scanning and push protection are enabled org-wide on public repositories.
- Any change to workflows, templates, or governance policies must update this `README.md` in the same PR.
