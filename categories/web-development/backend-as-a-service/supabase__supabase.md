---
repository: supabase/supabase
url: https://github.com/supabase/supabase
category: web-development
subcategory: backend-as-a-service
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, package.json, Studio package manifest and root license declaration inspected
---

# supabase/supabase

**GitHub:** [https://github.com/supabase/supabase](https://github.com/supabase/supabase)  
**Category:** Web development / PostgreSQL development platform and backend-as-a-service  
**Default branch:** master  
**Audit status:** Manual static review of the monorepo, product architecture, Studio frontend workspace and root license. No Supabase stack, project or database was deployed.

## Technology stack

- **Core database:** PostgreSQL, with the Supabase platform built from several open-source services and extensions.
- **Monorepo/tooling:** pnpm workspaces and Turborepo for JavaScript/TypeScript applications and packages.
- **Dashboard:** Supabase Studio uses Vite and a modern TypeScript/React UI stack.
- **Platform services:** Auth, REST/GraphQL APIs, Realtime subscriptions, Storage, database functions, Edge Functions and vector/embedding tooling.
- **Deployment:** Hosted Supabase Cloud or self-hosted services using the official Docker-based stack.
- **License:** Root package manifest declares Apache-2.0 for the inspected monorepo entry point. Individual services, dependencies and extensions can have their own license files and notices.

## Core features

- Provides managed or self-hosted PostgreSQL databases.
- Adds user authentication and authorization, with database-backed access policies.
- Generates REST and GraphQL APIs from database schemas.
- Provides realtime database subscriptions and event-driven interfaces.
- Includes object/file storage, database functions and serverless Edge Functions.
- Offers AI/vector embedding tooling and a dashboard for database and project administration.
- Provides client SDKs and integration paths for common application frameworks.

## Why and how it is useful

Supabase is useful for developers who want PostgreSQL as the application data layer but also need integrated authentication, API access, realtime, file storage and serverless functions. It provides a Firebase-like developer experience around an open PostgreSQL foundation, while allowing the application to use SQL, database extensions and standard Postgres tooling.

## Evidence and verification status

- [Upstream README](https://github.com/supabase/supabase/blob/master/README.md)
- [Root package manifest](https://github.com/supabase/supabase/blob/master/package.json)
- [Studio package manifest](https://github.com/supabase/supabase/blob/master/apps/studio/package.json)
- [Official self-hosting documentation](https://supabase.com/docs/guides/self-hosting)
- Verified: product feature list, monorepo build scripts, pnpm/Turborepo usage, Studio package structure and root manifest's Apache-2.0 declaration.
- **Component/license caveat:** This is a monorepo containing several separately maintained services and extensions. The root package license field should not be treated as a blanket replacement for the license and notices of every component.
- **Self-hosting caveat:** The self-hosted stack includes multiple containers and services; plan database backups, secrets management, upgrades, storage, networking and monitoring.
- Not verified: service behavior, RLS policy correctness, backup recovery, Edge Function deployment, API compatibility or production readiness.
