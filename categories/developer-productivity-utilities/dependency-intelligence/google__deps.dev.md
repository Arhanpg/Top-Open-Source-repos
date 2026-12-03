---
repository: google/deps.dev
url: https://github.com/google/deps.dev
category: developer-productivity-utilities
subcategory: dependency-intelligence
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, API proto definitions, example client source and Apache-2.0 LICENSE inspected
---

# google/deps.dev

**GitHub:** [https://github.com/google/deps.dev](https://github.com/google/deps.dev)  
**Category:** Developer productivity and utilities / open-source dependency intelligence API  
**Default branch:** `main`  
**Audit status:** Manual static review of the API definition repository, REST/gRPC documentation, example applications and license. No API request or production service deployment was run.

## Technology stack

- **Project type:** API service definition and client-example repository for Google's hosted deps.dev service.
- **API protocols:** JSON over HTTP and gRPC.
- **Schema:** Protocol Buffer service definitions, including stable v3 and experimental v3alpha APIs.
- **Examples:** Go examples for artifact hash queries, container base-image identification, dependency graph resolution and license metadata retrieval from package lockfiles.
- **License:** Apache-2.0 for the repository code and API definitions.

## Core features

- Exposes repository/package metadata and dependency intelligence for open-source ecosystems.
- API examples query package details, dependency graphs, artifact relationships, container base images and dependency license data.
- Provides v3 API documentation with a stability guarantee and deprecation policy.
- Provides a v3alpha API with additional experimental features that may change incompatibly.
- Can be queried using standard HTTP clients or gRPC tooling such as grpcurl.

## Why and how it is useful

deps.dev is useful for developers and security teams who need to understand dependency relationships, package metadata and software supply-chain context. The repository is primarily an API contract and example-client collection; the hosted deps.dev service is operated separately by Google.

## Evidence and verification status

- [Upstream README](https://github.com/google/deps.dev/blob/main/README.md)
- [Stable v3 API definition](https://github.com/google/deps.dev/blob/main/api/v3/api.proto)
- [Experimental v3alpha definition](https://github.com/google/deps.dev/blob/main/api/v3alpha/api.proto)
- [Go example applications](https://github.com/google/deps.dev/tree/main/examples)
- [Apache-2.0 LICENSE](https://github.com/google/deps.dev/blob/main/LICENSE)
- Verified: hosted-service boundary, REST/gRPC access, stable/experimental API version distinction, example use cases and Apache-2.0 license.
- **API stability caveat:** README recommends v3 for most users and says v3alpha may change incompatibly. Prefer v3 for integrations unless an alpha-only capability is specifically required.
- **Service dependency caveat:** The repository does not provide a complete local copy of Google's hosted deps.dev production service. Availability, quotas and returned metadata depend on that external service.
- Not verified: API completeness, package coverage, response freshness, rate limits for a specific user, dependency-resolution accuracy or service uptime.
