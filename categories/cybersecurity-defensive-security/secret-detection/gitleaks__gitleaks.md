---
repository: gitleaks/gitleaks
url: https://github.com/gitleaks/gitleaks
category: cybersecurity-defensive-security
subcategory: secret-detection
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, go.mod and MIT LICENSE inspected
---

# gitleaks/gitleaks

**GitHub:** [https://github.com/gitleaks/gitleaks](https://github.com/gitleaks/gitleaks)  
**Category:** Cybersecurity and defensive security / secret detection  
**Default branch:** `master`  
**Audit status:** Manual static review of the secret-scanning CLI, Go module and current maintenance notice. No repository was scanned and no secret-detection benchmark was run.

## Technology stack

- **Language/runtime:** Go 1.24.11 in the inspected `go.mod`.
- **CLI framework/configuration:** Cobra and Viper.
- **Detection engine:** Pattern/rule-driven scanning with configurable rules, allowlists and report output.
- **Inputs:** Git history, working directories/files and standard input.
- **Distribution/integration:** Homebrew, Docker, Go installation, binaries, pre-commit hooks and GitHub Actions integrations are documented.
- **License:** MIT.

## Core features

- Detects likely secrets such as passwords, API keys and tokens in Git repositories, files and streamed input.
- Supports scanning current working trees and commit history.
- Provides configurable rules, allowlists and report formats.
- Can be integrated into pre-commit and CI workflows to catch accidental credential commits.
- Includes rule generation/configuration code and test fixtures in the repository.

## Why and how it is useful

Gitleaks is useful as a preventive control for reducing accidental credential exposure in source repositories and CI workflows. It can be run locally before commits or centrally as part of pull-request checks. Findings still require validation, and credentials that have already been committed should be rotated/revoked rather than merely removed from the latest file.

## Evidence and verification status

- [Upstream README](https://github.com/gitleaks/gitleaks/blob/master/README.md)
- [Go module](https://github.com/gitleaks/gitleaks/blob/master/go.mod)
- [LICENSE](https://github.com/gitleaks/gitleaks/blob/master/LICENSE)
- Verified: Go version, CLI installation/integration paths, scanning input types and MIT license.
- **Maintenance caveat:** The current README explicitly states that Gitleaks is feature-complete and that future releases will be security patches only; new feature development is directed toward Betterleaks. Factor this into long-term tool selection.
- **Detection caveat:** Rule-based secret scanning can produce false positives and miss novel/obfuscated secrets. Treat a clean scan as one control, not proof that a repository contains no credentials.
- **Incident caveat:** When a real token/key is found, revoke/rotate it and investigate exposure; do not rely solely on deleting the matching line or rewriting recent history.
- Not verified: rule coverage, false-positive rates, performance on any repository, GitHub Action behavior or current third-party integrations.
