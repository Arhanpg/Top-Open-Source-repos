# GoogleCloudPlatform/ccaas-ip-info

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/ccaas-ip-info
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:33:07+00:00

## Project purpose

A serverless middleware reference solution designed to enrich the **Google Contact Center AI Platform (CCaaS) Web SDK v3** with real-time geographic metadata and security risk assessments.

## Why this project is used

A serverless middleware reference solution designed to enrich the **Google Contact Center AI Platform (CCaaS) Web SDK v3** with real-time geographic metadata and security risk assessments.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, CSS, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @google-cloud/firestore, cors, express, helmet, jsonwebtoken
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.js, public/demo.js

## Setup and usage

No setup information established.

## Limitations and caveats

- CCAI Platform Geo-Enrichment & Security Layer: A serverless middleware reference solution designed to enrich the **Google Contact Center AI Platform (CCaaS) Web SDK v3** with real-time geographic metadata and security risk assessments.
- CCAI Platform Geo-Enrichment & Security Layer: By identifying a client's IP address, geolocation, ISP, and network privacy status (VPN/Datacenter/Hosting) before a session is initialized, organizations can automate intelligent routing, prevent fraudulent interactions, enforce IP/country blocklists, and deliver localized customer experiences.
- CCAI Platform Geo-Enrichment & Security Layer: The architecture supports **Multi-Token Merging**, allowing applications to pass existing CRM/application context (e.g., loyalty tiers, account status) signed with a dedicated upstream key (APP_TOKEN_SECRET) into the service, where it is cryptographically verified and merged with live geo-security data into a single CCaaS JSON Web Token (JWT) signe
- Security Enforcement Modes: | Setting | Match Result | User Experience |
- Security Enforcement Modes: | :--- | :--- | :--- |
- Security Enforcement Modes: | HARD_BLOCK | Service returns 403 Forbidden (or 503 if lookup is unavailable) | Chat widget fails to mount; user is blocked at initialization. |
- Security Enforcement Modes: | PASS_THROUGH | is_ip_blocked / is_country_blocked set to "true" in JWT | Chat mounts; Virtual Agent / Routing Rules route session to a dedicated Security Queue. |

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/ccaas-ip-info/blob/main/README.md
- README SHA: aa740521cc0a11199041e27369603127c735aa89
- Manifests: Dockerfile, package.json
- Sampled source files: index.js, public/demo.js
- Git tree state: captured
- Evidence fingerprint: 2e2e83d468e9996081c8fd6536b3d2d7b1d274c5b1d2f7a6e793fdeb6828060e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
