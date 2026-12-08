# aws-samples/sample-amazon-dynamodb-saas-tenant-isolation-dotnet

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-dynamodb-saas-tenant-isolation-dotnet](https://github.com/aws-samples/sample-amazon-dynamodb-saas-tenant-isolation-dotnet)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-dynamodb-saas-tenant-isolation-dotnet/blob/main/README.md)
- README blob SHA: 4aa61071188be580c63c0b5bfee64af64eae79ca
- README bytes captured: 9304
- README truncated at capture limit: False
- Repository ID: 1343631107
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample demonstrates how a multi-tenant SaaS application can enforce tenant isolation when accessing Amazon DynamoDB using the Token Vending Machine (TVM) pattern in .NET 10.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:05:57+00:00

### Short excerpt (up to 300 words)

> Multi-tenant applications must ensure 1. The Lambda function .NET 10 SDK — For demonstration purposes only;

### README headings

- SaaS Tenant Isolation for Amazon DynamoDB using Token Vending Machine (.NET)
- Overview
- How it works
- Key IAM concept: session policy intersection
- Architecture
- Prerequisites
- Project structure
- Deploying
- 1. Bootstrap CDK (once per account/region)
- 2. Publish the Lambda function (Native AOT — must run before cdk deploy)
- 3. Deploy all infrastructure
- Manual smoke test
- Insert a CompanyX employee
- Insert a CompanyY employee
- Invoke for CompanyX — returns only CompanyX data
- Integration tests
- Cleaning up
- Limitations
- Related resources
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Multi-tenant applications must ensure

### Architecture and design: How it works

> 1. The Lambda function

### Technology and requirements: Prerequisites

> .NET 10 SDK —

### Limitations and security: Limitations

> For demonstration purposes only;

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 18,373 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- DynamoDbTenantIsolation.sln (capture: captured)
- src/Function/Function.csproj (capture: captured)
- src/Infrastructure/Infrastructure.csproj (capture: captured)
- tests/IntegrationTests/IntegrationTests.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-08-23T12:56:05Z
- Last pushed: 2026-08-23T10:21:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-dynamodb-saas-tenant-isolation-dotnet)
- [README](https://github.com/aws-samples/sample-amazon-dynamodb-saas-tenant-isolation-dotnet/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-dynamodb-saas-tenant-isolation-dotnet/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-dynamodb-saas-tenant-isolation-dotnet/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
