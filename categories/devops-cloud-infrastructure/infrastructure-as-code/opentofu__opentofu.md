---
repository: opentofu/opentofu
url: https://github.com/opentofu/opentofu
category: devops-cloud-infrastructure
subcategory: infrastructure-as-code
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod, MPL-2.0 LICENSE and IaC command model inspected
---

# opentofu/opentofu

**GitHub:** [https://github.com/opentofu/opentofu](https://github.com/opentofu/opentofu)  
**Category:** DevOps, cloud and infrastructure / infrastructure as code  
**Default branch:** `main`  
**Audit status:** Manual static review of the IaC workflow, Go module, provider ecosystem and license. No infrastructure plan/apply was executed.

## Technology stack

- **Language/runtime:** Go; `go.mod` declares Go 1.27.4.
- **Configuration language:** Declarative HashiCorp Configuration Language (HCL).
- **Execution model:** CLI-based planning and application of infrastructure changes, using provider plugins and state.
- **Cloud integrations:** Dependencies include cloud SDKs and integrations for AWS, Azure, Google Cloud and other infrastructure providers.
- **License:** Mozilla Public License 2.0 (MPL-2.0).

## Core features

- Defines, provisions and versions infrastructure through declarative configuration.
- Generates an execution plan before changes are applied, showing the intended create/update/delete operations.
- Builds a resource dependency graph to determine safe operation ordering.
- Uses state to map declared resources to real infrastructure and track changes.
- Supports reusable modules, provider plugins and remote state/backends.
- Provides a CLI workflow for initialization, planning, applying, refreshing and destroying infrastructure.

## Why and how it is useful

OpenTofu is useful for teams that want infrastructure changes managed as version-controlled code with reviewable plans and repeatable provider integrations. It supports infrastructure lifecycle management across cloud and other services while keeping deployment configuration auditable.

## Evidence and verification status

- [Upstream README](https://github.com/opentofu/opentofu/blob/main/README.md)
- [Go module](https://github.com/opentofu/opentofu/blob/main/go.mod)
- [LICENSE](https://github.com/opentofu/opentofu/blob/main/LICENSE)
- [Official documentation](https://opentofu.org/docs/)
- Verified: project purpose, IaC planning/resource graph positioning, Go version, cloud SDK dependency families and MPL-2.0 license.
- **License caveat:** MPL-2.0 is file-level copyleft. Review the notice and source-sharing requirements for modified covered files when redistributing OpenTofu or derivative works.
- **Operational caveat:** A plan is based on the current configuration, provider behavior, state and credentials. Inspect saved plans, protect state files/secrets, review provider permissions and use approvals for production applies.
- **Compatibility caveat:** Provider and module compatibility changes with OpenTofu versions. Check provider requirements and state migration guidance before switching tools or upgrading.
- Not verified: provider behavior, plan/apply correctness, state locking, cloud compatibility, security or production infrastructure changes.
