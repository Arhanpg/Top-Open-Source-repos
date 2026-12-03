---
repository: mehrdoost/devsecops-radar
url: https://github.com/mehrdoost/devsecops-radar
category: cybersecurity-defensive-security
subcategory: devsecops
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, Business Source License 1.1 and scanner plugin metadata inspected
---

# mehrdoost/devsecops-radar

**GitHub:** [https://github.com/mehrdoost/devsecops-radar](https://github.com/mehrdoost/devsecops-radar)  
**Category:** Cybersecurity and defensive security / DevSecOps dashboard and scanner aggregation  
**Default branch:** `main`  
**Audit status:** Manual static review of the Python package, scanner plugin entry points, dashboard positioning and license. No CI/CD environment, repository, container or attack simulation was scanned.

## Technology stack

- **Language/runtime:** Python 3.11 to below 4.0; package `devsecops-radar` version 0.5.0.
- **Application:** Flask/Waitress dashboard and CLI; SQLAlchemy, Pydantic and ChromaDB dependencies.
- **Scanner plugins:** Entry points for Trivy, Semgrep, Poutine, Zizmor and Gitleaks.
- **Optional features:** LiteLLM/tiktoken AI integration, Semgrep extras, dependency-confusion checks and optional encrypted storage.
- **Build/package:** Setuptools; CLI entry points `devsecops-radar` and `devsecops-radar-web`.
- **License:** Business Source License 1.1 (BSL-1.1), with a non-production-only additional use grant and stated change license Apache-2.0.

## Core features

- Aggregates security findings from multiple DevSecOps tools into a dashboard.
- README describes severity charts, trends, attack-path graphs, topology views and executive summaries.
- Provides scanner plugin interfaces for importing results from external SAST, vulnerability, secret and CI workflow tools.
- Includes policy/analysis and “what-if” simulation functionality described by the README.
- Supports local/offline operation claims and optional AI-based analysis integrations.

## Why and how it is useful

Pipeline Sentinel is useful as a dashboard/aggregation layer for organizations that already use multiple security scanners and want a consolidated view of CI/CD risk. It is not a replacement for the underlying scanners; the quality of its findings depends on their results, configuration and the way findings are normalized.

## Evidence and verification status

- [Upstream README](https://github.com/mehrdoost/devsecops-radar/blob/main/README.md)
- [Package metadata](https://github.com/mehrdoost/devsecops-radar/blob/main/pyproject.toml)
- [LICENSE](https://github.com/mehrdoost/devsecops-radar/blob/main/LICENSE)
- Verified: Python range, dependencies, plugin entry points, CLI/web commands, package status classifier and BSL-1.1 terms.
- **Critical license caveat:** The inspected LICENSE grants non-production use (development, testing, education and personal use) and expressly prohibits use in production environments—including active CI/CD pipelines, organizational security scanning or commercial service delivery—without a separate commercial agreement. The stated change date is 21 June 2030, when the change license becomes Apache-2.0. Review the exact BSL text for the version you intend to use.
- **Claim caveat:** README says the dashboard is fully offline and describes scanner/attack-path features. This audit did not run the application or independently test its network behavior and security findings.
- **Security caveat:** Imported scanner outputs can contain source paths, package information, secrets and vulnerability details. Protect the dashboard database, reports and web access accordingly.
- Not verified: scanner integrations, attack-path simulation, offline mode, AI summaries, dashboard security, false-positive handling or production operation.
