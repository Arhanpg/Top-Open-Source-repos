# awslabs/access-key-migration-assistant

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/access-key-migration-assistant
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-20T12:43:43+00:00

## Project purpose

**From long-lived IAM access keys to confident, controlled remediation.**

## Why this project is used

**From long-lived IAM access keys to confident, controlled remediation.**

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, CSS, Makefile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, aws-cdk, aws-cdk-lib, constructs, react, react-dom, react-router-dom, ts-node, typescript, vite
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: infra/lib/alarms.ts, infra/lib/alerts.ts, infra/lib/api-stack.ts, infra/lib/bedrock.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security scans: Run bash tools/run_security_scans.sh to scan the code (Bandit), the Python and Node dependencies (pip-audit,
- Security scans: npm audit), the CloudFormation (Checkov) and the shell scripts (ShellCheck), and to check that no real account ID,
- Security scans: key ID or private key is in a shipped file. Results for each release, and the findings that are accepted on purpose,
- Security scans: are in docs/SECURITY_SCANS.md.
- Security, contributing and licence: - Security posture, data handling and how to report a problem: SECURITY.md.
- Security, contributing and licence: - Threat model (STRIDE): docs/THREAT_MODEL.md.
- Security, contributing and licence: - Contributing: CONTRIBUTING.md. Code of conduct: CODE_OF_CONDUCT.md.
- Security, contributing and licence: - Licence: Apache-2.0, see LICENSE and NOTICE.

## Evidence and provenance

- README: https://github.com/awslabs/access-key-migration-assistant/blob/main/README.md
- README SHA: 1df463e6ba4313fa76ba795df249715e26c67f15
- Manifests: Makefile, infra/package.json, web/package.json
- Sampled source files: infra/lib/alarms.ts, infra/lib/alerts.ts, infra/lib/api-stack.ts, infra/lib/bedrock.ts
- Git tree state: captured
- Evidence fingerprint: 830bc4ea6c463b5415bae5c2527ebe663288971d55383c95b71fa0155a95cc2f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
