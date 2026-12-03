---
repository: localstack/localstack
url: https://github.com/localstack/localstack
category: devops-cloud-infrastructure
subcategory: cloud-emulation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README archive notice, pyproject.toml and Apache-2.0 LICENSE.txt inspected
---

# localstack/localstack

**GitHub:** [https://github.com/localstack/localstack](https://github.com/localstack/localstack)  
**Category:** DevOps, cloud and infrastructure / local AWS service emulation  
**Default branch:** `main`  
**Repository status:** Archived and read-only (per upstream README)  
**Audit status:** Manual static review of the archived repository, Python package metadata, AWS emulation positioning and license. No LocalStack container or cloud service emulator was launched.

## Technology stack

- **Language/runtime:** Python 3.10+.
- **Packaging:** Setuptools project `localstack-core`; core package metadata declares Apache-2.0.
- **Runtime dependencies:** AWS SDK packages (boto3/botocore), Docker client, Pydantic, Hypercorn, OpenAPI tooling, cryptography and supporting networking/runtime packages.
- **Execution model:** Container-based local cloud emulation, with core Python services and service-specific implementations.
- **License:** Apache-2.0 in the inspected root LICENSE.txt and package metadata.

## Core features

- Emulates AWS service APIs locally for development and integration testing.
- Provides local endpoints and containerized workflows so applications can test cloud integrations without creating every resource in an AWS account.
- Supports a broad collection of AWS-compatible service behaviors; exact coverage varies by service and edition/version.
- Offers Docker-based startup and CLI/configuration workflows for local development.
- README now directs users toward the unified LocalStack image and the current LocalStack offering.

## Why and how it is useful

LocalStack is useful for local integration testing of applications that use AWS APIs. It can shorten feedback loops, reduce dependence on cloud test accounts and make test environments easier to reproduce. Service emulation should still be treated as a development aid, not a substitute for verifying behavior against the real AWS services used in production.

## Evidence and verification status

- [Upstream README and archive notice](https://github.com/localstack/localstack/blob/main/README.md)
- [Python package metadata](https://github.com/localstack/localstack/blob/main/pyproject.toml)
- [LICENSE.txt](https://github.com/localstack/localstack/blob/main/LICENSE.txt)
- Verified: README archive notice, package name/Python floor, AWS/runtime dependency declarations and Apache-2.0 license.
- **Critical lifecycle caveat:** The README explicitly says this repository is archived and read-only as the project consolidates development into a unified LocalStack image. Do not select this repository as the active upstream for new development without checking the current official distribution and support path.
- **Compatibility caveat:** Emulation behavior can differ from the managed AWS service, especially for IAM, networking, event delivery, edge cases and service-specific semantics. Keep a cloud-backed integration test stage for production-critical paths.
- **Edition caveat:** The archived README points to the current LocalStack service and pricing options. Do not assume the old repository snapshot represents the capabilities or license terms of the currently offered product.
- Not verified: current service coverage, Docker image availability, test fidelity, API compatibility, performance or production readiness.
