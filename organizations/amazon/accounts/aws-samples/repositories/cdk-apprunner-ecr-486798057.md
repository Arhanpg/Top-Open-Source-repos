# aws-samples/cdk-apprunner-ecr

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/cdk-apprunner-ecr](https://github.com/aws-samples/cdk-apprunner-ecr)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/cdk-apprunner-ecr/blob/main/README.md)
- README blob SHA: 9264bff8a86d40b1c1c7094b34b9d95377899836
- README bytes captured: 21085
- README truncated at capture limit: False
- Repository ID: 486798057
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T10:26:34+00:00

### Short excerpt (up to 300 words)

> sudo yum -y install ***NOTE: If you are See CONTRIBUTING for more

### README headings

- Build, Run and Deploy your containerized Web Application using Docker, AWS App Runner and Elastic Container Registry
- Learning Outcomes:
- Before we start, prerequisites
- Install prerequisite packages
- Now that we have everything ready, Let's get started!
- Full deployment via AWS CDK - CDK Deploy
- CDK Code Review
- Images are built from a local Docker context directory (with a Dockerfile),
- uploaded to Amazon Elastic Container Registry (ECR) by the CDK toolkit and/or your app's CI/CD pipeline,
- and can be naturally referenced in your CDK app.
- https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_ecr_assets-readme.html#images-from-dockerfile
- The directory 'fluttersampleapp' includes a Dockerfile.
- To create a Service from local docker image asset directory built and pushed to Amazon ECR
- https://docs.aws.amazon.com/cdk/api/v2/docs/aws-apprunner-alpha-readme.html#ecr
- Observation during deployment
- Updating sample app and redeploy updates
- Deploy the changes
- Observe the deployment
- Result
- Notice the changes in the final app version:
- Clean up
- Optional: Deploy using existing ECR repository
- Build Docker image and push to ECR repository
- CDK Deploy
- CDK Code Review
- To create a Service from an existing ECR repository.
- An ECR repository 'apprunner-counterapp-repo' has been created from the CloudFormation template 'apprunnercfn.json' for the lab usage.
- (Optional) Updating code and redeploy
- Security
- Please help us improve by providing your feedback

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install prerequisite packages

> sudo yum -y install

### Technology and requirements: Before we start, prerequisites

> ***NOTE: If you are

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C++ | 33,655 |
| CMake | 15,916 |
| Dart | 11,886 |
| HTML | 7,890 |
| TypeScript | 3,620 |
| Swift | 2,316 |
| Dockerfile | 1,988 |
| JavaScript | 1,916 |
| C | 1,468 |
| Shell | 762 |
| Kotlin | 267 |
| Objective-C | 76 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk-apprunner-asset/package.json (capture: captured) — dependency clues: @aws-cdk/aws-apprunner-alpha, @aws-cdk/aws-ecr, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- cdk-apprunner-existing-repo/package.json (capture: captured) — dependency clues: @aws-cdk/aws-apprunner-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- cdk-apprunner-asset/fluttersampleapp/Dockerfile (capture: captured)
- cdk-apprunner-asset/fluttersampleapp/package.json (capture: captured) — dependency clues: @aws-cdk/aws-apprunner, @aws-cdk/aws-apprunner-alpha, @aws-cdk/aws-ecr
- cdk-apprunner-existing-repo/fluttercounterapp/Dockerfile (capture: captured)
- cdk-apprunner-asset/fluttersampleapp/android/build.gradle (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2024-06-18T01:53:31Z
- Last pushed: 2025-04-10T02:06:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/cdk-apprunner-ecr)
- [README](https://github.com/aws-samples/cdk-apprunner-ecr/blob/main/README.md)
- [Issues](https://github.com/aws-samples/cdk-apprunner-ecr/issues)
- [Releases](https://github.com/aws-samples/cdk-apprunner-ecr/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
