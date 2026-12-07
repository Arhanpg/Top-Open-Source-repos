# awslabs/agent-skill-for-database-cluster-groups

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/agent-skill-for-database-cluster-groups
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T02:22:49+00:00

## Project purpose

A database cluster group for Aurora holds a set of Aurora MySQL DB clusters, called member clusters, that you manage together. The group coordinates upgrades in waves, backups and point-in-time restores, and monitoring across its member clusters. Optional routing gives applications one routing endpoint, with data mappings that send each database or table to a member cluster, and data movement moves data between member clusters online. To learn more, see Overview of database cluster groups for Aurora.

## Why this project is used

A database cluster group for Aurora holds a set of Aurora MySQL DB clusters, called member clusters, that you manage together. The group coordinates upgrades in waves, backups and point-in-time restores, and monitoring across its member clusters. Optional routing gives applications one routing endpoint, with data mappings that send each database or table to a member cluster, and data movement moves data between member clusters online. To learn more, see Overview of database cluster groups for Aurora.

## Core features

- Answers questions about a database cluster group from its reference pages, and links the AWS documentation page for each topic.: Answers questions about a database cluster group from its reference pages, and links the AWS documentation page for each topic.
  - Evidence: README.md#What it does
- Shows where data mappings go, and how to add, change or remove one.: Shows where data mappings go, and how to add, change or remove one.
  - Evidence: README.md#What it does
- Guides a data move: preconditions, preview, move, monitoring, cutover or cancel, and verification.: Guides a data move: preconditions, preview, move, monitoring, cutover or cancel, and verification.
  - Evidence: README.md#What it does
- Checks whether a statement, join, transaction, driver or ORM works through the routing endpoint, and explains error codes.: Checks whether a statement, join, transaction, driver or ORM works through the routing endpoint, and explains error codes.
  - Evidence: README.md#What it does
- Plans group upgrades in waves, group backups and point-in-time restores.: Plans group upgrades in waves, group backups and point-in-time restores.
  - Evidence: README.md#What it does
- Asks for your confirmation before every change. See Safety.: Asks for your confirmation before every change. See Safety.
  - Evidence: README.md#What it does

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: evals/deterministic_checks.py, evals/docs_page_ids.py, evals/test_deterministic_checks.py

## Setup and usage

- Quick start: - "What would a database cluster group give our three Aurora MySQL clusters, and do our applications have to change?"
- Quick start: - "Where do data mappings go, and how do I map the orders database to member cluster shard-2?"
- Quick start: - "How do I move collocation tenant_042 to another member cluster and check the result?"

## Limitations and caveats

- Security: See CONTRIBUTING.md to report a security issue. Do not open a public issue.

## Evidence and provenance

- README: https://github.com/awslabs/agent-skill-for-database-cluster-groups/blob/main/README.md
- README SHA: ea729bfaa1ac81efe3afc1749fd144f833d6ad23
- Manifests: none
- Sampled source files: evals/deterministic_checks.py, evals/docs_page_ids.py, evals/test_deterministic_checks.py
- Git tree state: captured
- Evidence fingerprint: d1208a0d27a0c6c898eabb81e31039831182535f55c1b5f988d520d48ebe1c61

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
