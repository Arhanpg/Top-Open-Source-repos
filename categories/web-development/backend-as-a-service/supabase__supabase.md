---
repository: supabase/supabase
url: https://github.com/supabase/supabase
category: web-development
subcategory: backend-as-a-service
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, root LICENSE, package.json, monorepo and product architecture descriptions inspected
---

# supabase/supabase

**GitHub:** [https://github.com/supabase/supabase](https://github.com/supabase/supabase)  
**Category:** Web development / Postgres-centered backend platform  
**Default branch:** `master`  
**Audit status:** Manual static review of the Supabase product description, monorepo tooling and root license. No Supabase local stack, project, database or Edge Function was deployed.

## Technology stack

- **Platform model:** Postgres-centered backend platform composed of database, authentication, API, realtime, storage, functions and dashboard services.
- **Repository structure:** Large pnpm workspace/Turborepo monorepo with apps, packages, blocks, scripts, examples and Docker configuration.
- **Frontend/tooling:** JavaScript/TypeScript packages; root scripts include builds and tests for Studio, documentation, knowledge base, UI and design system.
- **Database/API:** PostgreSQL, auto-generated REST and GraphQL APIs, database functions and realtime subscriptions are described by the README.
- **AI features:** README links to vector/embedding and AI toolkit capabilities.
- **Root license:** Apache-2.0 in the root LICENSE and package metadata; individual integrated projects/tools may carry their own licenses.

## Core features

- Provides hosted PostgreSQL and self-hostable database infrastructure.
- Includes authentication and authorization for applications.
- Generates REST and GraphQL APIs from database schema.
- Supports realtime data subscriptions and database/Edge Functions.
- Provides file storage, dashboard and an AI/vector embeddings toolkit.
- Uses a combination of open-source components and Supabase-developed services rather than one single backend binary.

## Why and how it is useful

Supabase is useful for developers who want a Postgres-first backend with authentication, generated APIs, storage and realtime features in one developer platform. It suits prototypes and production application backends, while still allowing teams to use PostgreSQL directly and self-host the open-source stack.

## Evidence and verification status

- [Upstream README](https://github.com/supabase/supabase/blob/master/README.md)
- [Root LICENSE](https://github.com/supabase/supabase/blob/master/LICENSE)
- [Root package.json](https://github.com/supabase/supabase/blob/master/package.json)
- [Repository tree](https://github.com/supabase/supabase/tree/master)
- [Official documentation](https://supabase.com/docs)
- Verified: PostgreSQL development-platform positioning, listed product services, pnpm/Turborepo monorepo structure and root Apache-2.0 licensing.
- **License caveat:** Supabase is a collection of open-source components. The root Apache-2.0 notice is not a blanket substitute for inspecting the license of each bundled/integrated component before redistribution.
- **Service boundary:** Supabase Cloud is a managed service; the open-source repository and self-hosted stack do not by themselves provide the managed service's operational guarantees.
- Not verified: local deployment, RLS policies, Auth security, realtime delivery, storage durability, Edge Function behavior, AI/vector quality or production reliability.
