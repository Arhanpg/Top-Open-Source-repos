---
repository: appwrite/appwrite
url: https://github.com/appwrite/appwrite
category: web-development
subcategory: backend-as-a-service
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, LICENSE, composer.json, package.json and self-hosting/agent platform descriptions inspected
---

# appwrite/appwrite

**GitHub:** [https://github.com/appwrite/appwrite](https://github.com/appwrite/appwrite)  
**Category:** Web development / backend-as-a-service platform  
**Default branch:** `main`  
**Audit status:** Manual static review of the Appwrite backend platform, PHP package metadata, repository tooling and license. No Docker stack, SDK, project or MCP connection was deployed.

## Technology stack

- **Backend:** PHP application with Composer package/autoload structure; root package identifies `appwrite/server-ce`.
- **Repository tooling:** Private npm workspace for formatting/configuration plus Docker Compose and Dockerfiles for local/self-hosted deployment.
- **Architecture:** Large multi-package server repository with application, services and reusable Utopia packages.
- **Client ecosystem:** Appwrite client/server SDKs and web APIs; the README describes hosted MCP access for coding agents.
- **License:** BSD-3-Clause in the repository's LICENSE and Composer metadata.

## Core features

- Provides authentication and authorization for application users.
- Offers database services, including Appwrite databases and managed PostgreSQL/MySQL paths described in the README.
- Provides file storage with access control, image transformations and encryption-related capabilities.
- Supports serverless/event-driven functions, realtime subscriptions, messaging and site hosting.
- Offers generated REST APIs and GraphQL access.
- README positions Appwrite as an MCP/agent-first platform, allowing supported coding agents to work against a live Appwrite project through hosted MCP or application SDKs.
- Supports both managed Appwrite Cloud and self-hosted deployment.

## Why and how it is useful

Appwrite is useful when developers want a unified backend platform for web/mobile applications rather than independently assembling authentication, database, storage, functions, realtime and messaging services. Its managed and self-hosted paths support teams that want a BaaS workflow while retaining control over their deployment model.

## Evidence and verification status

- [Upstream README](https://github.com/appwrite/appwrite/blob/main/README.md)
- [LICENSE](https://github.com/appwrite/appwrite/blob/main/LICENSE)
- [Composer metadata](https://github.com/appwrite/appwrite/blob/main/composer.json)
- [Root package.json](https://github.com/appwrite/appwrite/blob/main/package.json)
- [Official documentation](https://appwrite.io/docs)
- Verified: PHP server package, BSD-3-Clause declaration, root workspace, product feature list and cloud/self-hosting/agent-facing positioning.
- **License caveat:** This dossier records the root LICENSE and Composer project's BSD-3-Clause declaration. Review any separately bundled or third-party components before redistribution.
- **Operational caveat:** Self-hosting requires managing Docker services, database/storage persistence, secrets, updates, backups, network access and authentication configuration.
- **Product boundary:** Managed Appwrite Cloud and a self-hosted deployment have different operational responsibilities and potentially different service limits/features.
- Not verified: stack deployment, SDK correctness, MCP permissions, database isolation, function sandboxing, storage access-control behavior, performance or production security.
