# awslabs/devsecops-pre-commit-and-cicd-template

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/devsecops-pre-commit-and-cicd-template
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:03:18+00:00

## Project purpose

This repository provides pre-commit hooks and CI/CD pipeline configurations for GitHub Actions, GitLab CI, and Azure DevOps to automatically run security, code quality, and formatting checks before each commit and in your CI/CD pipeline.

## Why this project is used

This repository provides pre-commit hooks and CI/CD pipeline configurations for GitHub Actions, GitLab CI, and Azure DevOps to automatically run security, code quality, and formatting checks before each commit and in your CI/CD pipeline.

## Core features

- **ASH Security Scanning**: Comprehensive security scanning with Bandit, Semgrep, detect-secrets, Checkov, and more: **ASH Security Scanning**: Comprehensive security scanning with Bandit, Semgrep, detect-secrets, Checkov, and more
  - Evidence: README.md#Pipeline Features
- **Ferret Scan**: Specialized PII and sensitive data detection: **Ferret Scan**: Specialized PII and sensitive data detection
  - Evidence: README.md#Pipeline Features
- **GitLab Security Dashboard Integration**: Findings appear in GitLab's Vulnerability Report: **GitLab Security Dashboard Integration**: Findings appear in GitLab's Vulnerability Report
  - Evidence: README.md#Pipeline Features
- **Merge Request Widgets**: Security findings displayed in MR overview: **Merge Request Widgets**: Security findings displayed in MR overview
  - Evidence: README.md#Pipeline Features
- **SARIF/SAST Report Format**: Compatible with GitLab's security features: **SARIF/SAST Report Format**: Compatible with GitLab's security features
  - Evidence: README.md#Pipeline Features
- **Linting Checks**: Ruff linting runs before security scans: **Linting Checks**: Ruff linting runs before security scans
  - Evidence: README.md#Pipeline Features
- **License Compliance**: Automated license checking: **License Compliance**: Automated license checking
  - Evidence: README.md#Pipeline Features
- **Python 3.13**: Uses latest stable Python version: **Python 3.13**: Uses latest stable Python version
  - Evidence: README.md#Pipeline Features
- **Pip Caching**: Faster builds with dependency caching: **Pip Caching**: Faster builds with dependency caching
  - Evidence: README.md#Pipeline Features

## Technology stack

- Languages: Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: setup.sh

## Setup and usage

- Hook fails with installation errors: - Ensure you have Python 3.7+ installed
- Hook fails with installation errors: - All hooks run in isolated Python virtual environments
- Hook fails with installation errors: - Check individual hook documentation for specific requirements
- Usage Examples: **Quick run (one-liner):**
- Usage Examples: TEMP_SETUP="$(mktemp -d)" && git clone https://github.com/awslabs/devsecops-pre-commit-and-cicd-template.git "$TEMP_SETUP/repo" && bash "$TEMP_SETUP/repo/setup.sh" && rm -rf "$TEMP_SETUP"
- Usage Examples: **Step-by-step (review before running):**
- Usage Examples: Create secure temp directory:
- Usage Examples: TEMP_SETUP="$(mktemp -d)"

## Limitations and caveats

- 1. Security Only (.pre-commit-config-security.yaml): **What it includes:**
- 1. Security Only (.pre-commit-config-security.yaml): - ✅ Security scanning (ASH, Ferret Scan)
- 1. Security Only (.pre-commit-config-security.yaml): - ✅ License compliance checking
- 1. Security Only (.pre-commit-config-security.yaml): - ✅ Basic code quality checks (JSON/YAML validation, private key detection)
- 1. Security Only (.pre-commit-config-security.yaml): - ✅ Infrastructure security (CloudFormation + Terraform validation)
- 1. Security Only (.pre-commit-config-security.yaml): - ✅ Python dependency vulnerability scanning
- 1. Security Only (.pre-commit-config-security.yaml): **What it does NOT include:**
- 1. Security Only (.pre-commit-config-security.yaml): - ❌ No automatic code formatting

## Evidence and provenance

- README: https://github.com/awslabs/devsecops-pre-commit-and-cicd-template/blob/main/README.md
- README SHA: f87e1f6aec6284fe806a499cfbc2c8e3b752abe0
- Manifests: none
- Sampled source files: setup.sh
- Git tree state: captured
- Evidence fingerprint: a2c249e268f2c6fcb7e51a3ca02fc34c500b4f84a0c8c4e000d8ec952b4f9b44

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
