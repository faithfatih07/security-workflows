# Project Security Template

Starter files for a new repository. They connect the project to the shared
security engine and stop secrets from being committed.

## Included

| File | Purpose |
|---|---|
| `.github/workflows/security.yml` | Calls the shared engine (pinned to a commit SHA, v1.0.0) on pushes, pull requests, weekly and on demand |
| `.github/dependabot.yml` | Weekly updates for pinned Actions, and the engine once it has release tags |
| `.pre-commit-config.yaml` | Gitleaks, private-key detection and a 1 MB file-size limit before every commit |
| `.gitignore` | Secrets (`.env`), keys, databases, backups, Python/Node/Xcode/Unity build output |

## One-time setup per clone (macOS)

```bash
brew install pre-commit gitleaks
pre-commit install
```

## One-time setup per repository on GitHub

Repository settings are not copied by templates. After the first workflow run:

1. **Settings → Rules → Rulesets → New branch ruleset**, target `main`.
2. Enable **Require status checks to pass** and add `security / Security gate`.
3. Enable **Block force pushes** and **Restrict deletions**.

Private repositories need GitHub Pro (included in the Student Developer Pack)
for rulesets.

## What the engine checks

Gitleaks (full history), Trivy (fixable CRITICAL/HIGH), Semgrep, and CodeQL on
public repositories only. Results appear on each run's **Summary** page.
Details: [security-engine branch](https://github.com/faithfatih07/security-workflows/tree/security-engine).

## If a secret is committed anyway

Revoke and rotate the secret first; removing it from Git comes second, because
anyone who saw the commit may already have it.
