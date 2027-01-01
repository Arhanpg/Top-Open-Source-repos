# microsoft/CATBootcampFeedback

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/CATBootcampFeedback
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:22:44+00:00

## Project purpose

A comprehensive web-based feedback collection system for CAT Bootcamp modules with admin management, QR code generation, and live feedback counting.

## Why this project is used

CAT Bootcamp Feedback Application

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML, CSS, TSQL, Python, Shell, PowerShell, Bicep
- Frameworks/libraries: Unknown / not established
- Dependency names: @azure/communication-email, @azure/functions, @azure/static-web-apps-cli, @playwright/test, bcryptjs, jsonwebtoken, mssql, node-cache, playwright
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: api/src/index.js, api/src/functions/audit-log.js, api/src/functions/count.js, api/src/functions/create-event-from-template.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security Benefits: - âœ… **Encryption at Rest** - All secrets encrypted in Key Vault
- Security Benefits: - âœ… **Managed Identities** - No credentials stored in code or config
- Security Benefits: - âœ… **Least Privilege** - Function Apps only have get and list permissions
- Security Benefits: - âœ… **Audit Logs** - All secret access logged in Azure Monitor
- Security Benefits: - âœ… **Separate Secrets** - Dev and prod environments fully isolated
- Security Benefits: See scripts/README.md for complete Key Vault documentation.
- Browser Compatibility: - âœ… Chrome (recommended)
- Browser Compatibility: - âœ… Modern mobile browsers

## Evidence and provenance

- README: https://github.com/microsoft/CATBootcampFeedback/blob/main/README.md
- README SHA: 41099202e121ae6258bfe07e67224aa26065bf98
- Manifests: api/package.json, scripts/package.json, tests/package.json
- Sampled source files: api/src/index.js, api/src/functions/audit-log.js, api/src/functions/count.js, api/src/functions/create-event-from-template.js
- Git tree state: captured
- Evidence fingerprint: 748dae23cb83697e5a74add5898ceffd715d7654fd1c2ea037f6d76ffe401347

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
