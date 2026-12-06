# aws-samples/microservices-dotnet-aws-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/microservices-dotnet-aws-cdk](https://github.com/aws-samples/microservices-dotnet-aws-cdk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/microservices-dotnet-aws-cdk/blob/main/README.md)
- README blob SHA: 2c7dbb9b43999c3f91835b7341eb888b0e19de68
- README bytes captured: 4860
- README truncated at capture limit: False
- Repository ID: 441326534
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository contains a sample implementation of Fanout Architecture using .NET6 Worker Services to process messages from Amazon SNS Topic and Amazon SQS Queue. Since the Worker Services would have no UI, to operate this solution, you need Observability implemented. In this repository, you can also find sample .NET Observability implementation using the combination of AWS X-Ray and Amazon CloudWatch. To provision this solution, you can use AWS CDK to implement your modern Infrastructure as Code, using .NET C# to provision all AWS Resources your application needs.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T22:12:48+00:00

### Short excerpt (up to 300 words)

> **Componets:** 1. .NET8 Web Before exploring the code, See CONTRIBUTING for more

### README headings

- Sample .NET8 Worker Services with AWS CDK and AWS Fargate
- Architecture
- Guide to deploy and test the sample
- Prerequisites
- **Deployment Script**
- Test the Solution
- .NET Observability with X-Ray and CloudWatch
- Clean up Resources
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> **Componets:** 1. .NET8 Web

### Technology and requirements: Prerequisites

> Before exploring the code,

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 64,462 |
| PowerShell | 4,311 |
| Shell | 4,061 |
| Dockerfile | 2,053 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- DemoSolution.sln (capture: captured)
- Common/Amazon.CDK.AWS.ECS.MyExtention/Amazon.CDK.AWS.ECS.MyExtensions.csproj (capture: captured)
- ServicesWorkerDb/src/apps/WorkerDb/Dockerfile (capture: captured)
- ServicesWorkerDb/src/apps/WorkerDb/WorkerDb.csproj (capture: captured)
- ServicesWorkerDb/src/infra/src/Infra.sln (capture: captured)
- ServicesWorkerIntegration/src/apps/WorkerIntegration/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 32
- Forks at capture: 7
- Last updated: 2026-10-24T08:27:53Z
- Last pushed: 2026-01-09T18:58:55Z
- Topics: aws-cdk, aws-cloudwatch, aws-ecs-fargate, aws-xray, cdk, cdk-dotnet, cdk-examples, dotnet, dotnet6

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/microservices-dotnet-aws-cdk)
- [README](https://github.com/aws-samples/microservices-dotnet-aws-cdk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/microservices-dotnet-aws-cdk/issues)
- [Releases](https://github.com/aws-samples/microservices-dotnet-aws-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
