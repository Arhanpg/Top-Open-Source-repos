---
repository: metabase/metabase
url: https://github.com/metabase/metabase
category: data-engineering-data-science
subcategory: business-intelligence
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, deps.edn, package.json and root AGPL/commercial/embedding license notices inspected
---

# metabase/metabase

**GitHub:** [https://github.com/metabase/metabase](https://github.com/metabase/metabase)  
**Category:** Data engineering and data science / business intelligence and embedded analytics  
**Default branch:** `master`  
**Audit status:** Manual static review of the BI product, Clojure/Java and frontend dependency manifests, product capabilities and split licensing. No Metabase application was launched or connected to a database.

## Technology stack

- **Backend:** Clojure/JVM application with dependencies declared in `deps.edn`, JDBC/database access, server middleware and application services.
- **Frontend:** JavaScript/TypeScript and React-based web application; root `package.json` declares Node.js 22+ and Bun 1.0+ for frontend/tooling workflows.
- **Data connectivity:** JDBC and database-specific drivers, with community drivers documented separately.
- **Product surfaces:** Query builder, SQL editor, dashboards, data modeling/transforms, alerts, subscriptions, semantic layer, APIs and embedded analytics.
- **License:** Split license. Source outside the top-level `enterprise` directory is AGPL-3.0; files inside `enterprise` are under the Metabase Commercial License unless otherwise noted. Embedding software has a separate license notice.

## Core features

- Lets business users ask questions of connected data without writing SQL, while providing a SQL editor for advanced analysis.
- Builds interactive dashboards with filters, subscriptions, alerts and scheduled delivery.
- Supports data modeling and transforms for preparing analytics-ready tables and canonical metrics.
- Provides AI-assisted Metabot features and an Agent API, according to the README.
- Supports permissions for internal users and embedded analytics use cases.
- Provides Git-based synchronization for supported semantic-layer content and API access for integrations.

## Why and how it is useful

Metabase is useful for teams that want a self-hosted or hosted BI layer with both no-code exploration and direct SQL access. It supports internal dashboards, operational reporting and customer-facing embedded analytics, while offering a simpler end-user workflow than requiring every user to write queries.

## Evidence and verification status

- [Upstream README](https://github.com/metabase/metabase/blob/master/README.md)
- [Clojure dependency manifest](https://github.com/metabase/metabase/blob/master/deps.edn)
- [Frontend package manifest](https://github.com/metabase/metabase/blob/master/package.json)
- [Root license map](https://github.com/metabase/metabase/blob/master/LICENSE.txt)
- [AGPL-3.0 license](https://github.com/metabase/metabase/blob/master/LICENSE-AGPL.txt)
- [Metabase Commercial License notice](https://github.com/metabase/metabase/blob/master/LICENSE-MCL.txt)
- [Embedding license agreement](https://github.com/metabase/metabase/blob/master/LICENSE-EMBEDDING.txt)
- Verified: product features, Clojure dependency stack, Node/Bun tooling requirements and explicit AGPL/commercial/embedding license boundaries.
- **Critical license caveat:** The top-level license map says code outside `enterprise/` is AGPL, while the `enterprise/` tree is generally under the Metabase Commercial License. The embedding software has a separate agreement. Do not characterize the entire repository or all product binaries as AGPL-only.
- **Product boundary:** Metabase Cloud, open-source self-hosted editions, Enterprise features and embedding software have different support and license terms. Confirm the selected distribution before building a commercial product around it.
- Not verified: database connectivity, query correctness, permission isolation, embedded analytics behavior, AI features, performance or production security.
