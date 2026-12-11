# aws-samples/sample-supabase-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-supabase-on-aws](https://github.com/aws-samples/sample-supabase-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-supabase-on-aws/blob/main/README.md)
- README blob SHA: 959fe0dd9e6893387514176050991ac39ffdebcf
- README bytes captured: 13848
- README truncated at capture limit: False
- Repository ID: 1185972022
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:40:11+00:00

### Short excerpt (up to 300 words)

> **Gateway JWT Minting** pattern: AWS account with AdministratorAccess All database connections use

### README headings

- Supabase-on-AWS
- Architecture
- Services
- Infrastructure
- Prerequisites
- Quick Start
- 1. Request ACM certificate
- 2. Configure
- Choose environment template
- cp config.production.json config.json  # production
- Edit config.json: fill in accountId, region, certificate ARN, domain
- 3. Bootstrap CDK (first time only)
- 4. Build & push Docker images
- Generate lockfiles if missing
- Download RDS CA certificate (required for SSL verification)
- Build all 8 services
- 5. Deploy infrastructure
- 6. Configure DNS
- 7. Create first project
- 8. Add more clusters and projects
- Pass a suffix to name the cluster (supabase-worker-<suffix>)
- No argument = auto-generated timestamp suffix
- 9. Run tests
- Common Commands
- Build single service
- Services: functions | kong | postgrest-lambda | tenant-manager
- postgres-meta | studio | function-deploy | auth
- Deploy infrastructure changes
- Force ECS redeployment
- Check service status

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> **Gateway JWT Minting** pattern:

### Technology and requirements: Prerequisites

> AWS account with AdministratorAccess

### Limitations and security: Security

> All database connections use

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 34,714,749 |
| Go | 2,162,038 |
| JavaScript | 1,560,223 |
| PLpgSQL | 306,919 |
| Python | 287,801 |
| SCSS | 197,294 |
| Shell | 166,154 |
| CSS | 165,860 |
| Lua | 37,638 |
| Smarty | 26,773 |
| Dockerfile | 15,764 |
| Makefile | 6,357 |
| Elixir | 2,136 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, typescript
- tests/requirements.txt (capture: captured) — dependency clues: black, pylint, pytest, pytest-cov, requests, supabase, urllib3
- app/function-deploy/Makefile (capture: captured)
- app/function-deploy/package.json (capture: captured) — dependency clues: @aws-sdk/client-secrets-manager, @types/node, eslint, prettier, prettier-plugin-sql-cst, rimraf, sass, supabase, supports-color, tailwindcss, tsx, turbo, typescript, zod
- app/functions/Dockerfile (capture: captured)
- app/functions/requirements.txt (capture: captured) — dependency clues: flask, gunicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 7
- Forks at capture: 1
- Last updated: 2026-11-11T03:25:06Z
- Last pushed: 2026-11-20T14:07:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-supabase-on-aws)
- [README](https://github.com/aws-samples/sample-supabase-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-supabase-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-supabase-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
