# MasterZ1311 Community Health & CI Templates

Default community health files, issue/PR templates, and reusable CI/security workflows for public repositories under [`MasterZ1311`](https://github.com/MasterZ1311).

GitHub automatically applies root-level health files (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `PULL_REQUEST_TEMPLATE.md`, and `ISSUE_TEMPLATE/`) to any public `MasterZ1311` repository that does not define its own.

## What's included

| Path | Purpose |
| --- | --- |
| `CONTRIBUTING.md` | Branch/PR workflow, Conventional Commits, and local setup expectations |
| `CODE_OF_CONDUCT.md` | Contributor Covenant v2.1 |
| `SECURITY.md` | Supported versions, private disclosure channels, and response SLAs |
| `PULL_REQUEST_TEMPLATE.md` | Standard PR summary, changes, test plan, and security/docs checklist |
| `ISSUE_TEMPLATE/` | Bug report, feature request, and template chooser configuration |
| `dependabot.yml` | Template for weekly `npm`, `pip`, `cargo`, `gradle`, and `github-actions` updates (copy into a repo's `.github/dependabot.yml`) |
| `.github/workflows/secret-scan.yml` | SHA-pinned Gitleaks secret scanning (standalone + `workflow_call`) |
| `.github/workflows/codeql.yml` | SHA-pinned CodeQL SAST reusable workflow template (`workflow_call` + `workflow_dispatch`) |

## Using the reusable workflows

Copy `dependabot.yml` to `.github/dependabot.yml` in a target repository (removing ecosystems the repo does not use).

To call the security workflows from another repository, add a workflow file under `.github/workflows/`:

```yaml
name: Security Checks

on:
  push:
    branches: [main]
  pull_request:

jobs:
  secret-scan:
    uses: MasterZ1311/.github/.github/workflows/secret-scan.yml@main
    permissions:
      contents: read
      pull-requests: read

  codeql:
    uses: MasterZ1311/.github/.github/workflows/codeql.yml@main
    with:
      languages: '["python", "javascript-typescript"]'
    permissions:
      actions: read
      contents: read
      security-events: write
```
