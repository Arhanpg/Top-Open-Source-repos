---
repository: appwrite/appwrite
url: https://github.com/appwrite/appwrite
category: web-development
subcategory: backend-as-a-service
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, composer.json and BSD-3-Clause license declaration inspected
---

# appwrite/appwrite

**GitHub:** [https://github.com/appwrite/appwrite](https://github.com/appwrite/appwrite)  
**Category:** Web development / self-hosted backend-as-a-service platform  
**Default branch:** master  
**Audit status:** Manual static review of the PHP backend source, Composer metadata, product/API scope and license. No Appwrite installation, database project or function deployment was executed.

## Technology stack

- **Backend/runtime:** PHP server application; Composer package metadata identifies appwrite/server-ce.
- **Application architecture:** Modular server with service packages for authentication, databases, storage, functions, messaging, realtime and related platform capabilities.
- **Deployment:** Docker-based self-hosting and a separate managed Appwrite Cloud offering.
- **Client integration:** Language-specific client SDKs, REST APIs and agent tooling.
- **AI/agent interface:** README describes hosted MCP access through OAuth and a self-hosted MCP option.
- **License:** BSD-3-Clause in the inspected Composer project metadata.

## Core features

- Provides user authentication and authorization, including email/password, SMS, OAuth and anonymous sessions.
- Provides database collections, document APIs, file storage and realtime subscriptions.
- Runs serverless functions and supports messaging/notifications.
- Provides hosting and application-oriented platform features.
- Offers a unified dashboard/API with client SDKs for web and mobile applications.
- Includes MCP integration so coding agents can operate on an authorized Appwrite project.

## Why and how it is useful

Appwrite is useful for teams that want a unified backend for web and mobile applications without building authentication, database APIs, file storage, realtime and function execution separately. It can be self-hosted for infrastructure control or used through Appwrite Cloud when a managed backend is preferred.

## Evidence and verification status

- [Upstream README](https://github.com/appwrite/appwrite/blob/master/README.md)
- [Composer manifest](https://github.com/appwrite/appwrite/blob/master/composer.json)
- [LICENSE](https://github.com/appwrite/appwrite/blob/master/LICENSE)
- [Official documentation](https://appwrite.io/docs)
- Verified: server package identity, Composer license declaration, platform product list, SDK/MCP onboarding and self-hosted/cloud positioning.
- **Deployment caveat:** Self-hosted Appwrite is a multi-service platform. Production operation requires persistent storage, secrets, TLS, backup/restore, queue/worker health and correct networking.
- **Security caveat:** Appwrite stores user identity, uploaded files and application data. Set least-privilege permissions, project/API-key scopes, OAuth callback restrictions and network boundaries.
- **Product boundary:** The open-source server and Appwrite Cloud are separate deployment models; do not assume every managed feature or operational guarantee exists in a self-hosted installation.
- Not verified: server build, service interoperability, permission isolation, function execution, backup recovery, performance or production readiness.
