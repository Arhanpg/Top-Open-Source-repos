---
repository: outline/outline
url: https://github.com/outline/outline
category: desktop-self-hosted
subcategory: knowledge-bases
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, BSL-1.1 LICENSE and application architecture inspected
---

# outline/outline

**GitHub:** [https://github.com/outline/outline](https://github.com/outline/outline)  
**Category:** Desktop and self-hosted software / collaborative team knowledge base  
**Default branch:** `main`  
**Audit status:** Manual static review of the full-stack knowledge-base application, Node runtime/build manifest and license restrictions. No Outline server, identity provider or storage backend was deployed.

## Technology stack

- **Frontend:** React and TypeScript web application.
- **Backend:** Node.js server with API, collaboration, websocket, worker and scheduled services.
- **Build/runtime:** Yarn workspace; inspected `package.json` requires selected Node 22, 24 or 26 patch-level ranges.
- **Infrastructure:** Production deployment docs describe database, object/file storage, authentication and container-based installation.
- **License:** Business Source License 1.1 (BSL-1.1), with Apache-2.0 change license.

## Core features

- Collaborative team knowledge base and document/wiki workspace.
- Supports team documents, collections, rich editing and collaborative workflows.
- Provides search, user authentication, permissions, API integrations and translation/localization.
- Offers hosted Outline and self-hosting via container images and documented production deployment.
- Includes server-side collaboration, background jobs and websocket services.
- Supports integrations and extensions through the application API and plugin architecture.

## Why and how it is useful

Outline is useful for organizations that want a structured internal knowledge base with team collaboration, document permissions and search. The public source is the application behind Outline's hosted/self-hosted product, but the current BSL terms restrict some commercial service uses.

## Evidence and verification status

- [Upstream README](https://github.com/outline/outline/blob/main/README.md)
- [package.json](https://github.com/outline/outline/blob/main/package.json)
- [BSL-1.1 LICENSE](https://github.com/outline/outline/blob/main/LICENSE)
- [Self-hosting documentation](https://docs.getoutline.com/s/hosting/)
- Verified: React/Node architecture, required Node version ranges, deployment surfaces and license terms for Outline 1.13.0.
- **Critical license caveat:** The inspected BSL-1.1 Additional Use Grant excludes use for a “Document Service”—a commercial offering that lets third parties create teams and documents controlled by those third parties. The Change Date is 15 November 2030, when this licensed work changes to Apache-2.0. Review the exact license for the version being used.
- **Product boundary:** Hosted Outline, self-hosted Outline and enterprise/commercial licensing are not interchangeable; confirm whether the intended deployment and business model fit the current grant.
- **Operational caveat:** Production self-hosting requires correctly configured identity/authentication, database, object storage, backups and network security.
- Not verified: deployment, encryption/auth flows, collaboration concurrency, search correctness, API security or production readiness.
