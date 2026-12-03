# aws-samples/aws-proton-saas-tenant-provisioning-and-deployments

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-proton-saas-tenant-provisioning-and-deployments](https://github.com/aws-samples/aws-proton-saas-tenant-provisioning-and-deployments)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-proton-saas-tenant-provisioning-and-deployments/blob/main/README.md)
- README blob SHA: 910bbe9fba5687c49836a67a93cf516911e3ee4c
- README bytes captured: 39734
- README truncated at capture limit: False
- Repository ID: 653668119
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:29:51+00:00

### Short excerpt (up to 300 words)

> Below is the high Install jq Make sure See CONTRIBUTING for more

### README headings

- Automating SaaS tenant provisioning and deployments with AWS Proton and AWS Step Functions
- What use cases does this solution address?
- 1. Silo or Hybrid SaaS deployments, with support of tier based customization
- 2. Support Canary deployments ([staggered deployments](https://aws.amazon.com/builders-library/automating-safe-hands-off-deployments/#Production_deployments)) across tenants
- Solution Overview
- Deploying the solution
- Step 1. Prerequisites
- Step 2. Fork and clone the repository
- Step 3. Create Connection to your GitHub repository
- Step 4. Create a link to your repository inside AWS Proton
- Step 5. Create Proton Provisioning roles
- Step 6. Create tenant environment template inside AWS Proton
- Step 7. Create the service template for the SaaS application
- Step 8. Create the service definition and service pipeline
- Step 9. Tenant provisioning
- Step 9a. Create tenant environment
- Step 9b. Deploying the SaaS Application inside the tenant environment
- Step 9c. Validating the deployment
- Step 10. (Optional) Provision more tenants
- Step 11. Understanding the CI/CD pipeline
- Step 12: Update the SaaS application
- (Optional) Step 13: Experiment with Deployment waves
- (Optional) Step 14: Creating Cross Account Tenant Environments
- (Optional) Step 15: Deploying a Serverless Application
- Cleanup steps
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution Overview

> Below is the high

### Technology and requirements: Step 1. Prerequisites

> Install jq Make sure

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 32,471 |
| JavaScript | 5,079 |
| HTML | 1,902 |
| CSS | 1,433 |
| Python | 1,328 |
| Shell | 530 |
| Dockerfile | 67 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- containerized-saas-application/Dockerfile (capture: captured)
- serverless-saas-application/package.json (capture: captured) — dependency clues: @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- tenant-env-template/v1/infrastructure/package.json (capture: captured) — dependency clues: @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- service-templates/ecs-fargate-service/v1/instance_infrastructure/package.json (capture: captured) — dependency clues: @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- service-templates/ecs-fargate-service/v1/pipeline_infrastructure/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- service-templates/serverless-service/v1/instance_infrastructure/package.json (capture: captured) — dependency clues: @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 6
- Last updated: 2026-01-22T02:09:57Z
- Last pushed: 2023-10-18T19:32:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-proton-saas-tenant-provisioning-and-deployments)
- [README](https://github.com/aws-samples/aws-proton-saas-tenant-provisioning-and-deployments/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-proton-saas-tenant-provisioning-and-deployments/issues)
- [Releases](https://github.com/aws-samples/aws-proton-saas-tenant-provisioning-and-deployments/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
