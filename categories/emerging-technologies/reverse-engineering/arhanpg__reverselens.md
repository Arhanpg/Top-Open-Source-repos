---
repository: Arhanpg/ReverseLens
url: https://github.com/Arhanpg/ReverseLens
category: emerging-technologies
subcategory: reverse-engineering
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, backend Maven POM, frontend package.json, worker requirements.txt, pyproject.toml, Compose deployment and Apache-2.0 LICENSE inspected
---

# Arhanpg/ReverseLens

**GitHub:** [https://github.com/Arhanpg/ReverseLens](https://github.com/Arhanpg/ReverseLens)  
**Category:** Emerging technologies / authorized reverse-engineering and analysis workbench  
**Default branch:** `main`  
**Audit status:** Manual static review of the current architecture, technology manifests, Compose deployment, authorization policy and license. No analysis job, APK, browser capture, reverse-engineering engine or end-to-end acceptance test was executed.

## Technology stack

- **Control plane/backend:** Java 21, Spring Boot 3.5.7, Spring Web, Actuator, Validation, Spring Data JDBC and Redis, Flyway and PostgreSQL JDBC.
- **Frontend:** Next.js 15.5.29, React 19.1.10 and TypeScript 5.8.3.
- **UI/analysis visualization:** Monaco Editor, Cytoscape.js and React Flow.
- **Worker:** Python service using Redis queues, HTTP callbacks and Android analysis packages including Androguard, APKiD and APKLeaks.
- **Persistence/queue:** PostgreSQL 16.6 and Redis 7.4.2 in the inspected Compose file.
- **Deployment:** Docker Compose with separate API/worker services, private backend network, named volumes, health checks, read-only containers, dropped Linux capabilities and resource limits.
- **License:** Apache-2.0 in the inspected root LICENSE.

## Core features

- Provides a local-first workbench for authorized Android artifact and web client analysis.
- Android scope includes APK/AAB/split-package handling and independent engine adapters for DEX, Flutter, React Native/Hermes and native ARM libraries.
- Web scope includes authorized browser capture and analysis of DOM, JavaScript bundles, assets, routes and browser-visible network observations.
- Keeps each analysis engine's raw output, logs, version and metrics separately before normalizing observations.
- Provides code/artifact viewing, graph exploration, evidence provenance, annotations, search/filtering and report exports including JSON, Markdown and SARIF 2.1.0.
- Includes benchmarking concepts for recovery coverage, precision/recall when ground truth exists, runtime, memory, output size, repeatability and evidence quality.
- The README states that phases 0–8 are merged into `main`; Phase 9 end-to-end integration and remaining-work closure is under review.

## Why and how it is useful

ReverseLens is useful as a multi-engine workbench for comparing what different authorized reverse-engineering and web-analysis tools can recover from the same input. Its emphasis on preserving raw outputs and provenance makes it more suitable for reproducible analysis and benchmarking than a single decompiler wrapper. It also provides an architecture for separating the web/API control plane from isolated analysis workers.

## Evidence and verification status

- [Upstream README](https://github.com/Arhanpg/ReverseLens/blob/main/README.md)
- [Backend Maven POM](https://github.com/Arhanpg/ReverseLens/blob/main/backend/pom.xml)
- [Frontend package manifest](https://github.com/Arhanpg/ReverseLens/blob/main/frontend/package.json)
- [Worker requirements](https://github.com/Arhanpg/ReverseLens/blob/main/worker/requirements.txt)
- [Compose deployment](https://github.com/Arhanpg/ReverseLens/blob/main/compose.yaml)
- [LICENSE](https://github.com/Arhanpg/ReverseLens/blob/main/LICENSE)
- [Phase 9 implementation notes](https://github.com/Arhanpg/ReverseLens/blob/main/docs/phase-9/IMPLEMENTATION.md)
- Verified: Java/Spring Boot versions, PostgreSQL/Redis services, frontend framework versions, base Python worker dependencies, Apache-2.0 license and README-reported project phase status.
- **Project-status caveat:** README says phases 0–8 are merged and Phase 9 is under review. It also explicitly leaves production firewall/VM validation, legal review, representative APK testing and independently reviewed ground-truth acceptance as maintainer tasks.
- **Authorization caveat:** The README scopes the project to user-owned artifacts, authorized assessments and local labs. Web capture requires explicit target scope, allowlisting and egress controls; do not use it to bypass authentication, paywalls, anti-bot systems or access controls.
- **Security caveat:** APKs, archives, binaries and web responses are untrusted. Maintain worker isolation, bounded resources, restricted network egress, secrets redaction and separate storage permissions. The Compose hardening in the file is source evidence, not a substitute for production deployment review.
- **Tooling caveat:** Some specialist engines are optional/pre-provisioned adapters with their own installation and licensing requirements. The worker requirements file lists only the base Python dependencies; it does not establish that every optional analysis engine is installed.
- Not verified: end-to-end operation, analyzer correctness, browser capture safety, worker escape resistance, evidence integrity under attack, benchmark reproducibility, production networking or security.
