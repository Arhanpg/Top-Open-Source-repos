# aws-samples/sample-hospitality-systems

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-hospitality-systems](https://github.com/aws-samples/sample-hospitality-systems)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-hospitality-systems/blob/main/README.md)
- README blob SHA: 44a0c9b2e9415c56c4ac33c21e6857e943caa160
- README bytes captured: 17815
- README truncated at capture limit: False
- Repository ID: 1263426926
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:30:03+00:00

### Short excerpt (up to 300 words)

> **Central Reservation System (CRS)** If you just want The platform is organized You also need an **No secrets in the

### README headings

- AnyCompany Hotels & Resorts — Serverless Hospitality Platform
- Features
- Architecture
- Checkout Billing & Housekeeping Workflow
- Quick Start
- 1. Configure an AWS profile with admin-level permissions
- 2. Store your Stripe test secret in Secrets Manager
- 3. Deploy the whole stack (VPC, Aurora, Cognito, APIs, Lambdas, ...)
- 4. Run migrations 001–006, then seed properties + Cognito users + loyalty data
- (see DEPLOYMENT.md Steps 4–6 for the exact commands)
- 5. Configure the Stripe webhook, then build & deploy both frontends
- Project Structure
- Prerequisites
- Deployment
- 1. Deploy the infrastructure
- 2. Initialize the database
- 3. Configure Stripe & deploy the frontends
- Activity simulator (optional — OFF by default)
- API Reference
- CRS API (guest-facing)
- PMS API (staff-facing)
- Security
- Production hardening
- Testing
- Documentation
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Central Reservation System (CRS)**

### Getting started and usage: Quick Start

> If you just want

### Architecture and design: Architecture

> The platform is organized

### Technology and requirements: Prerequisites

> You also need an

### Limitations and security: Security

> **No secrets in the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 806,187 |
| TypeScript | 321,188 |
| PLpgSQL | 36,469 |
| Shell | 17,408 |
| CSS | 7,267 |
| Makefile | 5,875 |
| HTML | 1,539 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured)
- e2e/package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudformation, @aws-sdk/client-secrets-manager, @playwright/test
- frontend/package.json (capture: captured) — dependency clues: @stripe/react-stripe-js, @stripe/stripe-js, @tailwindcss/vite, @tanstack/react-query, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, axios, date-fns, react, react-dom, react-router-dom, tailwindcss, typescript, vite
- pms-frontend/package.json (capture: captured) — dependency clues: @tailwindcss/vite, @tanstack/react-query, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/react-dom, @vitejs/plugin-react, @vitest/coverage-v8, aws-amplify, axios, date-fns, jsdom, lucide-react, react, react-dom, react-router-dom, recharts, tailwindcss, typescript
- src/layers/common/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, idna, psycopg, pydantic, pyjwt, stripe, tzdata

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-10-11T09:29:03Z
- Last pushed: 2026-10-08T15:47:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-hospitality-systems)
- [README](https://github.com/aws-samples/sample-hospitality-systems/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-hospitality-systems/issues)
- [Releases](https://github.com/aws-samples/sample-hospitality-systems/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
