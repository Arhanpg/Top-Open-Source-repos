---
repository: googlecloudplatform/reference-harness
url: https://github.com/googlecloudplatform/reference-harness
category: cybersecurity-defensive-security
subcategory: agent-security
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, Apache-2.0 LICENSE and scanner/agent architecture inspected
---

# googlecloudplatform/reference-harness

**GitHub:** [https://github.com/googlecloudplatform/reference-harness](https://github.com/googlecloudplatform/reference-harness)  
**Category:** Cybersecurity and defensive security / AI-assisted application security testing  
**Default branch:** `master`  
**Audit status:** Manual static review of the Python package, Google ADK agent pipeline, scanner integrations and license. No target repository was scanned, exploit-validation environment launched or remediation patch applied.

## Technology stack

- **Language/runtime:** Python 3.11 to below 3.14; package/CLI name `rh`, version 1.4 in the inspected `pyproject.toml`.
- **Agent framework:** Google Agent Development Kit (ADK), with Google GenAI instrumentation and Tree-sitter language parsers.
- **Static scanners:** README describes parallel integration with Semgrep, Trivy, Bandit and Gitleaks.
- **Pipeline:** Scanner findings and agent-discovered findings are triaged, sandbox-validated, reported and optionally converted into remediation proposals.
- **Sandbox options:** README names Docker, macOS sandbox-exec and Linux firejail for validation.
- **License:** Apache-2.0.

## Core features

- Combines conventional SAST, dependency/image scanning and secret detection with an AI-guided codebase review.
- Uses language-aware parsing and playbook skills to organize vulnerability discovery.
- Includes downstream finding deduplication/triage and a validation stage before remediation proposals.
- README describes AST-grounded patches, review choices and optional pull-request creation.
- Provides a Python CLI and deployment documentation for local/cloud execution.

## Why and how it is useful

Reference Harness is useful as an experimental architecture for combining deterministic security scanners with an AI agent that reviews application logic and helps triage findings. It demonstrates a pipeline in which scanners, agent reasoning, sandbox validation and human-reviewed remediation are separated rather than relying on a single LLM response.

## Evidence and verification status

- [Upstream README](https://github.com/googlecloudplatform/reference-harness/blob/master/README.md)
- [Package metadata](https://github.com/googlecloudplatform/reference-harness/blob/master/pyproject.toml)
- [LICENSE](https://github.com/googlecloudplatform/reference-harness/blob/master/LICENSE)
- [Design specification](https://github.com/googlecloudplatform/reference-harness/blob/master/DESIGN_SPEC.md)
- Verified: Python range, Google ADK and Tree-sitter dependencies, named scanner integrations, sandbox options and Apache-2.0 license.
- **Claim caveat:** README calls the project a production-ready release candidate and reports 100% recall/0% false positives on OWASP NodeGoat and a synthetic corpus. These are repository-maintainer claims; they were not independently reproduced in this audit and should not be generalized to arbitrary codebases.
- **Authorization/safety caveat:** Run scans and validation only against repositories and systems you own or are explicitly authorized to assess. Sandbox validation reduces risk but does not itself prove complete isolation.
- **Human review caveat:** AI-generated patches and findings can be incorrect. Review every proposed code change and test it before merging.
- Not verified: build, scanner coverage, true-positive/false-positive rates, sandbox containment, vulnerability discovery quality or safe patch application.
