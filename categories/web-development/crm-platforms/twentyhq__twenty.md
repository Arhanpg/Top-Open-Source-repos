---
repository: twentyhq/twenty
url: https://github.com/twentyhq/twenty
category: web-development
subcategory: crm-platforms
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, root LICENSE, server package.json and frontend package.json inspected
---

# twentyhq/twenty

**GitHub:** [https://github.com/twentyhq/twenty](https://github.com/twentyhq/twenty)  
**Category:** Web development / open-source CRM and extensible business platform  
**Default branch:** master  
**Audit status:** Manual static review of the CRM monorepo, backend/frontend package metadata, app-development model and split-license map. No Twenty instance or custom app was deployed.

## Technology stack

- **Application architecture:** TypeScript monorepo with separate frontend, server, worker, CLI and developer-tool packages.
- **Backend:** Node.js server with application APIs, database/ORM, background workers and ClickHouse integration.
- **Frontend:** React-based web client built with Vite; frontend manifest declares Node.js 26.5.1+ and Yarn 4.0.2+.
- **API/data model:** GraphQL and REST APIs, custom objects/fields, views, workflows and application manifests.
- **AI integration:** Server package depends on AI SDK providers for Anthropic, OpenAI, Google, Mistral, Groq, AWS Bedrock and compatible endpoints.
- **License:** Split. Most source is AGPL-3.0 with a Twenty Application Exception; explicitly marked Enterprise files use a commercial license; selected SDK, CLI, UI and app packages use MIT.

## Core features

- Provides an extensible CRM for managing contacts, companies, opportunities and business workflows.
- Lets developers define custom objects, fields and views as code.
- Supports apps and extensions through a CLI, SDKs, manifests and component tooling.
- Includes workflow automation, agents, APIs, webhooks and customizable business logic.
- Provides self-hosting through Docker Compose as well as a hosted cloud offering.
- Offers an interface designed for technical teams that want to version and extend CRM behavior like the rest of their codebase.

## Why and how it is useful

Twenty is useful for organizations that need a customizable CRM and want control over their data model and workflows. Its object/view model and developer SDKs support extending CRM behavior as code, while self-hosting can give teams more infrastructure control than a purely hosted CRM.

## Evidence and verification status

- [Upstream README](https://github.com/twentyhq/twenty/blob/master/README.md)
- [Root LICENSE map](https://github.com/twentyhq/twenty/blob/master/LICENSE)
- [Server package manifest](https://github.com/twentyhq/twenty/blob/master/packages/twenty-server/package.json)
- [Frontend package manifest](https://github.com/twentyhq/twenty/blob/master/packages/twenty-front/package.json)
- [Official documentation](https://docs.twenty.com/)
- Verified: CRM/product scope, server/frontend package layout, Node/Yarn engine requirements, AI provider SDK declarations and root license map.
- **Critical license caveat:** The root LICENSE says most code is AGPL-3.0 subject to a Twenty Application Exception; some files are explicitly marked Enterprise/commercial, while selected tooling and UI/app packages are MIT. Check package.json license fields and file headers for the exact component you use.
- **Product boundary:** Twenty Cloud, self-hosted source and commercial/Enterprise features are not the same offering. Review current product terms and edition boundaries before embedding it in a commercial service.
- Not verified: build, migrations, custom app deployment, CRM data isolation, AI features, workflow execution or production security.
