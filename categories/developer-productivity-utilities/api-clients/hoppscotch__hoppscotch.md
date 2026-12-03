---
repository: hoppscotch/hoppscotch
url: https://github.com/hoppscotch/hoppscotch
category: developer-productivity-utilities
subcategory: api-clients
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, root package.json, MIT LICENSE and workspace layout inspected
---

# hoppscotch/hoppscotch

**GitHub:** [https://github.com/hoppscotch/hoppscotch](https://github.com/hoppscotch/hoppscotch)  
**Category:** Developer productivity and utilities / API development and testing ecosystem  
**Default branch:** `main`  
**Audit status:** Manual static review of the API client workspace, package manager/build scripts, self-hosting files and license. No API request, self-hosted instance or collection was executed.

## Technology stack

- **Frontend:** TypeScript/JavaScript web application with a multi-package workspace.
- **Package manager:** pnpm 10.34.9 in the inspected root manifest.
- **Workspace:** Root package `hoppscotch-app`, with packages under `packages/*`.
- **Build/test tooling:** pnpm recursive scripts for development, generation, linting, type checking and tests.
- **Deployment files:** Repository contains Docker Compose, Caddy configuration, Firebase and Netlify deployment files for different surfaces.
- **License:** MIT.

## Core features

- Provides a web-based API development environment for constructing requests and inspecting responses.
- Supports common HTTP methods and API-oriented workflows.
- README and documentation cover GraphQL, WebSocket and other API communication patterns.
- Provides request collections, environments and workspace-oriented collaboration features.
- Offers self-hosting and deployment resources alongside the hosted Hoppscotch service.
- Includes a multi-package frontend/backend structure and a reusable UI package.

## Why and how it is useful

Hoppscotch is useful for developers who need a browser-based API client and a broader environment for composing, organizing and testing API requests. The self-hostable source can also be evaluated by teams that prefer to operate their own API-development environment.

## Evidence and verification status

- [Upstream README](https://github.com/hoppscotch/hoppscotch/blob/main/README.md)
- [Root package.json](https://github.com/hoppscotch/hoppscotch/blob/main/package.json)
- [MIT LICENSE](https://github.com/hoppscotch/hoppscotch/blob/main/LICENSE)
- [Deployment/configuration files](https://github.com/hoppscotch/hoppscotch/tree/main)
- Verified: package version snapshot, pnpm workspace, recursive build/test/lint scripts, deployment file inventory and MIT license.
- **Product boundary:** The open-source repository, hosted Hoppscotch service and any enterprise/commercial capabilities may have different hosting, account and support arrangements.
- **Credential caveat:** API collections and environment variables can contain bearer tokens, API keys and other secrets. Protect exported collections, shared workspaces and self-hosted backups.
- Not verified: API protocol coverage, authentication behavior, collection sync, collaboration permissions, self-hosting, performance or production security.
