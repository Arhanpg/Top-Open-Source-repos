---
repository: dokploy/dokploy
url: https://github.com/dokploy/dokploy
category: devops-cloud-infrastructure
subcategory: self-hosted-deployment
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, package.json, LICENSE.MD and LICENSE_PROPRIETARY.md inspected
---

# dokploy/dokploy

**GitHub:** [https://github.com/dokploy/dokploy](https://github.com/dokploy/dokploy)  
**Category:** DevOps, cloud and infrastructure / self-hosted platform as a service  
**Default branch:** `canary`  
**Audit status:** Manual static review of the self-hosted deployment platform, pnpm workspace, deployment/monitoring integrations and split license notice. No Dokploy instance, Docker Swarm cluster or application was deployed.

## Technology stack

- **Runtime/package manager:** Node.js 24.22.1+ and pnpm 10.34.9 in the inspected root `package.json`.
- **Application:** TypeScript/JavaScript monorepo with pnpm workspaces under `apps/*` and `packages/*`.
- **Deployment:** Docker, Docker Compose and Docker Swarm integration; Traefik for routing/load balancing.
- **Platform services:** Application/database management, monitoring/metrics, logging, notifications and CLI/API.
- **License:** Root `LICENSE.MD` applies Apache-2.0 to content outside the named proprietary scope; `LICENSE_PROPRIETARY.md` defines Dokploy Source Available License (DSAL) v1.0 for content in a `/proprietary` directory, if present.

## Core features

- Provides a self-hostable PaaS for deploying applications and databases.
- Supports application runtimes such as Node.js, PHP, Python, Go and Ruby.
- Provisions/manages databases including MySQL, PostgreSQL, MongoDB, MariaDB, libsql and Redis, as listed in the README.
- Supports Docker Compose, multi-node Docker Swarm deployments and remote servers.
- Integrates Traefik for routing and load balancing.
- Includes templates, backups, monitoring, logs/metrics, notifications and CLI/API access.
- Can export logs and metrics to external observability systems such as Grafana/Loki, Prometheus/Mimir and third-party services.

## Why and how it is useful

Dokploy is useful for developers and small teams who want to self-host a deployment platform on a VPS or cluster. It combines application deployment, database management, routing, logs, metrics and notifications in one interface, reducing the need to assemble these platform services independently.

## Evidence and verification status

- [Upstream README](https://github.com/Dokploy/dokploy/blob/canary/README.md)
- [Root package manifest](https://github.com/Dokploy/dokploy/blob/canary/package.json)
- [LICENSE.MD](https://github.com/Dokploy/dokploy/blob/canary/LICENSE.MD)
- [LICENSE_PROPRIETARY.md](https://github.com/Dokploy/dokploy/blob/canary/LICENSE_PROPRIETARY.md)
- Verified: current default branch, pnpm workspace configuration, Node/pnpm engine requirements, named deployment integrations and license map.
- **License caveat:** The root license file states that content outside `/proprietary` is Apache-2.0, while content inside `/proprietary` (if present) is under DSAL v1.0. DSAL states production use of the covered software requires a valid commercial agreement. Check the exact path and component before redistributing or deploying it.
- **Branch caveat:** The inspected default branch is `canary`, so its README and package manifest may describe pre-release features. Choose a stable tagged release for production.
- **Operational caveat:** Dokploy holds deployment credentials and controls Docker/Swarm workloads. Restrict administrator access, remote SSH keys, secrets, networks and server permissions before exposing it to users.
- Not verified: installation, application deployments, backups/restores, multi-node failover, security boundaries, license applicability to every bundled component or production stability.
