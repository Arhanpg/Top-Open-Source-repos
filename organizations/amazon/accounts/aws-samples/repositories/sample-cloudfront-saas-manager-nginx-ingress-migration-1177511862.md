# aws-samples/sample-cloudfront-saas-manager-nginx-ingress-migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloudfront-saas-manager-nginx-ingress-migration](https://github.com/aws-samples/sample-cloudfront-saas-manager-nginx-ingress-migration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloudfront-saas-manager-nginx-ingress-migration/blob/main/README.md)
- README blob SHA: b6cc608b113c85a877958055720694cc54bae6ae
- README bytes captured: 7694
- README truncated at capture limit: False
- Repository ID: 1177511862
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample Terraform and Python tooling for migrating multi-tenant websites from nginx-ingress on Amazon EKS to Amazon CloudFront SaaS Manager multi-tenant distributions.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:52:00+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────────────────────────────────────────┐ │ Multi-Tenant Distribution See CONTRIBUTING for more

### README headings

- Sample CloudFront SaaS Manager Migration from nginx-ingress on Amazon EKS
- Background
- What's included
- Architecture
- Quick Start
- 1. Extract nginx-ingress configurations
- 2. Configure Terraform
- For private clusters
- Point to extracted sites
- 3. Deploy (two phases)
- Phase 1: Core infrastructure
- Set deploy_tenants = false in terraform.tfvars
- Phase 2: Deploy tenants
- Set deploy_tenants = true in terraform.tfvars
- Redirect types
- Configuration approaches
- Terraform variables
- Documentation
- Security
- Disclaimer
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────┐ │ Multi-Tenant Distribution

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 27,678 |
| HCL | 14,125 |
| JavaScript | 1,509 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- extract/requirements.txt (capture: captured) — dependency clues: PyYAML, kubernetes

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-06-23T02:27:34Z
- Last pushed: 2026-03-10T05:57:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloudfront-saas-manager-nginx-ingress-migration)
- [README](https://github.com/aws-samples/sample-cloudfront-saas-manager-nginx-ingress-migration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloudfront-saas-manager-nginx-ingress-migration/issues)
- [Releases](https://github.com/aws-samples/sample-cloudfront-saas-manager-nginx-ingress-migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
