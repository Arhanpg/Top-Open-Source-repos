---
repository: ecosyste-ms/repos
url: https://github.com/ecosyste-ms/repos
category: developer-productivity-utilities
subcategory: open-source-metadata
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gemfile, AGPL-3.0 LICENSE and data-license statement inspected
---

# ecosyste-ms/repos

**GitHub:** [https://github.com/ecosyste-ms/repos](https://github.com/ecosyste-ms/repos)  
**Category:** Developer productivity and utilities / open-source repository metadata API  
**Default branch:** `main`  
**Audit status:** Manual static review of the Rails API service, dependency manifest and code/data license distinction. No API endpoint, bulk crawl or local deployment was run.

## Technology stack

- **Language/framework:** Ruby 4.0.10 and Rails 8.1.4 in the inspected Gemfile.
- **Database/background jobs:** PostgreSQL, Redis and Sidekiq.
- **API implementation:** Rails REST API with OpenAPI/Swagger documentation and request clients for external Git hosting services.
- **Data sources/integrations:** GitHub/GitLab and other repository ecosystem metadata sources are described by the project.
- **License:** AGPL-3.0 for the code; API data is separately licensed CC BY-SA 4.0 according to the README.

## Core features

- Provides repository metadata for many open-source software ecosystems through a REST API.
- Supports queries around repository identity, activity and associated ecosystem information.
- Exposes API documentation and encourages clients to use the hosted repos.ecosyste.ms service.
- Provides development/deployment documentation and a Rails source repository for self-hosting or contributing.
- README states a default hosted API limit of 5,000 requests per hour per IP address, subject to change.

## Why and how it is useful

The repos API is useful for building open-source discovery dashboards, ecosystem analyses, dependency/repository research and other tools that need normalized metadata across source-control platforms. It is part of the broader Ecosyste.ms open datasets and tools platform.

## Evidence and verification status

- [Upstream README](https://github.com/ecosyste-ms/repos/blob/main/README.md)
- [Gemfile](https://github.com/ecosyste-ms/repos/blob/main/Gemfile)
- [AGPL-3.0 LICENSE](https://github.com/ecosyste-ms/repos/blob/main/LICENSE)
- [REST API documentation](https://repos.ecosyste.ms/docs)
- Verified: Rails/Ruby/database stack, API purpose, documented rate limit and separate code/data licensing statement.
- **Critical license caveat:** README says the source code is AGPL-3.0 while data returned by the API is CC BY-SA 4.0. These licenses govern different materials; review attribution/share-alike obligations for data and AGPL obligations for modified network-served code.
- **Service boundary:** The repository contains source for an API service. The public hosted repos.ecosyste.ms service is operated separately and may have its own rate limits and availability.
- Not verified: metadata coverage, repository counts, refresh cadence, data normalization quality, API throughput or production deployment.
