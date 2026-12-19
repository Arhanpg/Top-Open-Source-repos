# GoogleCloudPlatform/ccaas-bulk-sync

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/ccaas-bulk-sync
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:29:22+00:00

## Project purpose

Keeps users in Google Cloud Contact Center as a Service (CCaaS) in sync with groups in your user directory: Google Workspace, Microsoft Active Directory or Microsoft Entra ID. It maps directory groups to CCaaS roles and teams, then adds, updates or deactivates CCaaS users on a schedule or on demand.

## Why this project is used

Keeps users in Google Cloud Contact Center as a Service (CCaaS) in sync with groups in your user directory: Google Workspace, Microsoft Active Directory or Microsoft Entra ID. It maps directory groups to CCaaS roles and teams, then adds, updates or deactivates CCaaS users on a schedule or on demand.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML, HCL, Shell, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @azure/msal-node, @google-cloud/firestore, @google-cloud/scheduler, @google-cloud/secret-manager, @microsoft/microsoft-graph-client, @vue/compiler-dom, autoprefixer, express, express-rate-limit, google-auth-library, googleapis, helmet, ldapts, postcss, tailwindcss, vue
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.js, public/app.js, auth.js, authz.js

## Setup and usage

No setup information established.

## Limitations and caveats

- To 1.0.1 (security fix, GHSA-47vv-vx4f-pm44): Deployments created before 1.0.1 used --allow-unauthenticated, which made the API reachable without IAP through the *.run.app URL. After redeploying and completing step 6 (or, behind a load balancer, setting IAP_AUDIENCE):

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/ccaas-bulk-sync/blob/main/README.md
- README SHA: 8ab1cb61ac5ca5508fdfa2a303b2744889ee548c
- Manifests: Dockerfile, package.json
- Sampled source files: index.js, public/app.js, auth.js, authz.js
- Git tree state: captured
- Evidence fingerprint: 0b74e50b4c5795addc1a74e94761df3f00e7be979b8299e5189e3ffd5ebec6f5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
