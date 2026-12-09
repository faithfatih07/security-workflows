# Shared Security Engine (v1)

Reusable GitHub Actions workflow that every project calls instead of copying
scanner definitions. Projects start from the `project-template` branch.

## What runs

| Job | Public repo | Private repo | Fails the gate when |
|---|---|---|---|
| Gitleaks (full git history) | ✅ | ✅ | a secret is found in any commit |
| Trivy (dependencies, misconfig, secrets) | ✅ | ✅ | a fixable CRITICAL/HIGH issue is found |
| Semgrep (`p/default p/secrets`) | ✅ | ✅ | any rule matches |
| CodeQL (`security-extended`) | ✅ GitHub-hosted | ⏭ skipped | any analysis error |
| **Security gate** | ✅ | ✅ | any applicable job above did not succeed |

Findings are printed in each run's **Summary** page, so you do not need to
download reports. Public repositories also upload SARIF to Code Scanning.

## Design decisions

- **Every third-party action is pinned to a commit SHA.** Tags can be moved;
  in March 2026 almost every `aquasecurity/trivy-action` tag was repointed to
  credential-stealing code. Dependabot in calling repos keeps the SHAs current.
- **Semgrep and Gitleaks versions are pinned**; the Gitleaks binary is checked
  against its SHA-256.
- **CodeQL is skipped on private repositories.** Code scanning on private code
  needs GitHub Team/Enterprise with GitHub Code Security. The earlier
  self-hosted Mac runner path was removed: it was not licensed for this use,
  its `X64` label never matched the Apple-silicon Mac, and it executed CI code
  on the machine that holds local databases and secrets.
- Repository visibility is read from the API, so scheduled runs behave correctly.

## Inputs (optional)

```yaml
with:
  semgrep-configs: "p/default p/secrets"   # space-separated rulesets
  trivy-severity: "CRITICAL,HIGH"
```

## Releasing

Callers pin the engine to a **commit SHA** with the version in a comment:

```yaml
uses: faithfatih07/security-workflows/.github/workflows/reusable-security.yml@90383f1162acd140293a89555764e7d5d5b109b0 # v1.0.0
```

To release a new version: merge into `security-engine` (the PR run validates
the engine from the same commit), create a GitHub release tag `vX.Y.Z` on the
merge commit, and update callers' SHA (Dependabot does this once tags exist).

A passing gate means the scanners ran and found nothing above the thresholds.
It does not prove the project is free of vulnerabilities.
