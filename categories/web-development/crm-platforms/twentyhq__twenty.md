---
repository: twentyhq/twenty
url: https://github.com/twentyhq/twenty
category: web-development
subcategory: crm-platforms
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, package.json, LICENSE and workspace/license boundary declarations inspected
---

# twentyhq/twenty

**GitHub:** [https://github.com/twentyhq/twenty](https://github.com/twentyhq/twenty)  
**Category:** Web development / customizable CRM and application platform  
**Default branch:** `main`  
**Audit status:** Manual static review of the CRM product, TypeScript monorepo, developer SDK/app platform and split licensing. No CRM deployment, migration or custom application was built.

## Technology stack

- **Application:** TypeScript/React frontend and Node.js backend in a large monorepo.
- **Build/workspace:** Yarn 4 and Nx; root package declares Node 26.5.1 and Yarn 4.0.2+.
- **Backend services:** README links to APIs, webhooks, custom application runtime and app platform features.
- **Developer extension:** Twenty CLI and SDK for defining custom objects, fields and views as code.
- **License:** Split license. Most repository code is AGPL-3.0 with a Twenty Application Exception; certain files are under a commercial license; specified SDK/toolkit and UI packages are MIT-licensed.

## Core features

- Provides a CRM platform for managing business data, workflows and customer relationships.
- Lets technical teams define custom objects, fields and views as code using the Twenty CLI/SDK.
- Supports cloud and self-hosted operation.
- Provides API/webhook interfaces and an application platform for extending CRM functionality.
- Includes distinct packages for the core application, UI components, SDKs, developer tooling and enterprise features.

## Why and how it is useful

Twenty is useful for teams that need an open-source/customizable CRM and want to adapt the data model and user-facing application to their own business processes. Its developer SDK and application interfaces support building extensions rather than treating the CRM as a closed, fixed data model.

## Evidence and verification status

- [Upstream README](https://github.com/twentyhq/twenty/blob/main/README.md)
- [Root package.json](https://github.com/twentyhq/twenty/blob/main/package.json)
- [License map and terms](https://github.com/twentyhq/twenty/blob/main/LICENSE)
- [Official documentation](https://docs.twenty.com/)
- Verified: CRM/application-platform positioning, TypeScript monorepo, Node/Yarn/Nx tooling, SDK approach and explicit root license map.
- **Critical license caveat:** The LICENSE states that most code is AGPLv3 with an Application Exception, but files marked `@license Enterprise` are under commercial terms; several named developer/toolkit/UI packages are MIT. Check the exact file/package before copying, modifying or offering a hosted derivative.
- **Product boundary:** The repository's AGPL/exception permissions do not mean all commercial Twenty Cloud/Enterprise features are included under the same terms.
- Not verified: installation, CRM workflow correctness, object SDK behavior, data migration, permission isolation, enterprise features or production operation.
