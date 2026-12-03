---
repository: calcom/cal.diy
legacy_repository_slug: calcom/cal.com
url: https://github.com/calcom/cal.diy
category: web-development
subcategory: scheduling-applications
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: Cal.diy README, package.json, MIT LICENSE and official Cal.com transition announcement inspected
---

# calcom/cal.diy

**Current canonical public repository:** [https://github.com/calcom/cal.diy](https://github.com/calcom/cal.diy)  
**Original catalogue candidate:** calcom/cal.com  
**Category:** Web development / scheduling and booking platform  
**Default branch:** main  
**Audit status:** Manual static review of the current public community repository, package workspace and license, plus the official Cal.com repository transition announcement. No scheduling instance or calendar integration was deployed.

## Technology stack

- **Frontend/application:** Next.js and React.
- **API layer:** tRPC.
- **Styling:** Tailwind CSS.
- **Database/data layer:** PostgreSQL and Prisma ORM.
- **Media/video integration:** Daily.co integration is listed in the README.
- **Monorepo/build:** Yarn workspaces and Turborepo with apps, API, packages, embeds, app-store and feature modules.
- **Runtime requirement:** Node.js 18+ and PostgreSQL 13+ in the README prerequisites.
- **License:** MIT for the Cal.diy source repository.

## Core features

- Provides a self-hosted scheduling and booking application.
- Supports event types, booking pages, calendar availability and external integrations described by the community edition.
- Includes an app-store/integration framework and embeddable booking surfaces.
- Provides developer tooling and an API-oriented application architecture.
- Retains the core scheduling engine and booking infrastructure from the public Cal.com codebase.

## Why and how it is useful

Cal.diy is useful for individuals and self-hosters who want to operate a community scheduling platform under their own infrastructure. It can provide booking flows and scheduling integrations without using a managed scheduling service, while allowing developers to customize the application code.

## Evidence and verification status

- [Current upstream README](https://github.com/calcom/cal.diy/blob/main/README.md)
- [Root package manifest](https://github.com/calcom/cal.diy/blob/main/package.json)
- [MIT LICENSE](https://github.com/calcom/cal.diy/blob/main/LICENSE)
- [Official Cal.com transition announcement (15 April 2026)](https://cal.com/blog/cal-diy-open-source-to-closed-source)
- Verified: canonical public repository, MIT license, Next.js/tRPC/React/Tailwind/Prisma stack, Node/PostgreSQL prerequisites and monorepo workspace.
- **Critical repository/product caveat:** Cal.com announced on 15 April 2026 that its production codebase had moved from the public repository to a private repository. The public community code is now Cal.diy, a fork with enterprise/commercial code removed. This dossier therefore audits Cal.diy, not the private Cal.com production codebase.
- **Feature caveat:** README says Teams, Organizations, Insights, Workflows, SSO/SAML and other Enterprise-only features are not included in Cal.diy. Commercial/enterprise-ready use is directed to Cal.com; the Cal.diy README recommends personal, non-production self-hosting and warns that operators need server/database/security expertise.
- **Service boundary:** Cal.diy is self-hosted and the README says there is no managed Cal.diy service. Current Cal.com Cloud and on-prem enterprise products have separate terms and features.
- Not verified: booking correctness, calendar sync, OAuth integrations, deployment hardening, multi-user isolation, performance or production suitability.
