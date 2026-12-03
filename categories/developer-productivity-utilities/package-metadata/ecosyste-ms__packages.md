---
repository: ecosyste-ms/packages
url: https://github.com/ecosyste-ms/packages
category: developer-productivity-utilities
subcategory: package-metadata
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gemfile, AGPL-3.0 LICENSE and data-license statement inspected
---

# ecosyste-ms/packages

**GitHub:** [https://github.com/ecosyste-ms/packages](https://github.com/ecosyste-ms/packages)  
**Category:** Developer productivity and utilities / package and dependency metadata API  
**Default branch:** `main`  
**Audit status:** Manual static review of the Rails API, package/registry integration dependencies and code/data licensing. No package-registry crawl, API request or local deployment was run.

## Technology stack

- **Language/framework:** Ruby 4.0.10 and Rails 8.1.1 in the inspected Gemfile.
- **Database/background jobs:** PostgreSQL, SQLite for selected workflows, Redis and Sidekiq.
- **Package ecosystem parsing:** Dependencies include Bibliothecary, SPDX, semantic version parsing, package URL and registry-related tooling.
- **API:** REST API with OpenAPI/Swagger documentation.
- **License:** AGPL-3.0 for the code; API data is separately licensed CC BY-SA 4.0 according to the README.

## Core features

- Provides package, version and dependency metadata across open-source ecosystems and registries.
- Exposes package records and dependency relationships through a hosted API.
- Supports ecosystem-specific parsing and resolution through a collection of package/registry libraries.
- Provides documentation and example integrations for querying package metadata.
- Is part of the wider Ecosyste.ms services for open-source infrastructure analysis.

## Why and how it is useful

The packages API is useful for software supply-chain analysis, dependency discovery, package comparison and research into open-source registries. It can be combined with the Ecosyste.ms repositories API to connect package information with source repository metadata.

## Evidence and verification status

- [Upstream README](https://github.com/ecosyste-ms/packages/blob/main/README.md)
- [Gemfile](https://github.com/ecosyste-ms/packages/blob/main/Gemfile)
- [AGPL-3.0 LICENSE](https://github.com/ecosyste-ms/packages/blob/main/LICENSE)
- [REST API documentation](https://packages.ecosyste.ms/docs)
- Verified: Rails/Ruby dependencies, package/registry metadata focus, hosted API boundary and separate code/data licensing statement.
- **Critical license caveat:** README says source code is AGPL-3.0 while API data is CC BY-SA 4.0. Preserve attribution and review share-alike terms when reusing datasets; separately review AGPL obligations for modified service code.
- **Coverage caveat:** Registry availability, metadata completeness and update cadence depend on the service's collectors and external registry APIs. No package count or completeness claim was independently measured.
- Not verified: registry coverage, package/version normalization, dependency accuracy, API latency, data freshness or production deployment.
