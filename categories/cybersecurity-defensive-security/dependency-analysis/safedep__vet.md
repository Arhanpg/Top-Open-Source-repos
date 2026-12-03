---
repository: safedep/vet
url: https://github.com/safedep/vet
category: cybersecurity-defensive-security
subcategory: dependency-analysis
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: v2 README, go.mod, Apache-2.0 LICENSE and branch maturity notice inspected
---

# safedep/vet

**GitHub:** [https://github.com/safedep/vet](https://github.com/safedep/vet)  
**Category:** Cybersecurity and defensive security / software composition and dependency risk  
**Default branch:** `v2`  
**Audit status:** Manual static review of the v2 scanner, Go module dependencies, feature scope and license. No package, container, GitHub Actions workflow or AI-agent configuration was scanned.

## Technology stack

- **Language/runtime:** Go 1.27.3 in the inspected `v2` module.
- **CLI:** Cobra-based command-line interface; module path `github.com/safedep/vet/v2`.
- **Analysis libraries:** OSV-Scalibr, OSV vulnerability data, deps.dev APIs, CycloneDX, package-url, CEL policy evaluation, GitHub APIs and container-image tooling.
- **Inputs:** Package manifests/lockfiles, container images, GitHub Actions workflows and AI/cryptography package inventories, as described by the README.
- **License:** Apache-2.0.

## Core features

- Finds malicious packages, known vulnerabilities and risky dependency versions.
- Scans GitHub Actions workflows for unsafe triggers, template injection, exposed secrets and unpinned actions.
- Detects lockfile anomalies and dependencies from untrusted registries.
- Supports policy-as-code using CEL rules and fail thresholds.
- Produces CycloneDX xBOM/CBOM inventory and supports saved scan reports/SARIF output.
- README says scans do not upload source code; this is a project statement and should be confirmed against the selected configuration/network path.

## Why and how it is useful

vet is useful for developers and platform teams who need a CLI to assess third-party package, container and CI workflow risk before changes reach production. Its policy-as-code and saved-report options help integrate dependency checks into code review and DevSecOps pipelines.

## Evidence and verification status

- [Upstream README (v2)](https://github.com/safedep/vet/blob/v2/README.md)
- [Go module](https://github.com/safedep/vet/blob/v2/go.mod)
- [LICENSE](https://github.com/safedep/vet/blob/v2/LICENSE)
- [v2 release notes](https://github.com/safedep/vet/blob/v2/docs/release-notes/v2.0.0.md)
- Verified: Go version, dependency/tooling families, README scan capabilities, CLI/policy output descriptions and Apache-2.0 license.
- **Maturity caveat:** README explicitly marks branch `v2` as alpha and states that `v1` remains the latest release. Use v1 for stable release workflows unless you intentionally evaluate v2.
- **Privacy caveat:** README says vet sends no source code. This audit did not capture network traffic; review threat-intelligence lookups, telemetry settings and policy configuration before using it with sensitive repositories.
- Not verified: detection accuracy, vulnerability matching quality, false positives, offline behavior, runtime performance or CI policy enforcement.
