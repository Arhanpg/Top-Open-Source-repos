# aws-samples/sample-azure-functions-to-aws-lambda

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-azure-functions-to-aws-lambda](https://github.com/aws-samples/sample-azure-functions-to-aws-lambda)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-azure-functions-to-aws-lambda/blob/main/README.md)
- README blob SHA: 4a63d57bae29cd900a900240f9f23734f6add973
- README bytes captured: 9948
- README truncated at capture limit: False
- Repository ID: 1306268643
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository provides side-by-side .NET code samples for migrating Azure Functions to AWS Lambda.  It covers three common serverless patterns: HTTP APIs, queue-based message processing, and event-driven file upload handling. Each scenario includes the original Azure Functions implementation alongside its AWS Lambda equivalent.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:21:12+00:00

### Short excerpt (up to 300 words)

> samconfig.toml stores deployment parameters .NET 10 SDK Azure See SECURITY.md for production

### README headings

- Azure Functions to AWS Lambda — Migration Code Samples
- Solution Structure
- Triggers Demonstrated
- Infrastructure Deployment
- Azure (infra/azure/deploy.json)
- Option 1: Azure Portal (Manual)
- Option 2: Azure CLI
- Create resource group
- Deploy ARM template
- Option 3: CI/CD (GitHub Actions)
- .github/workflows/deploy-azure-infra.yml
- After deployment — get connection string (for local development):
- AWS (infra/aws/)
- About samconfig.toml
- Option 1: SAM CLI
- Option 2: Terraform
- Build and zip the Lambda code first
- PowerShell: Compress-Archive -Path "../../../src/AwsLambda/bin/Release/net10.0/publish/*" -DestinationPath "../../../src/AwsLambda/bin/Release/net10.0/publish.zip" -Force
- Deploy
- Option 2: Manual (Lambda Console)
- Option 3: CI/CD (GitHub Actions)
- .github/workflows/deploy-aws-lambda.yml
- Running Locally
- Prerequisites
- Azure Functions
- AWS Lambda (Local with SAM CLI)
- AWS Lambda (Deployed — Console Test Tab)
- Run Tests
- Security
- References

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About samconfig.toml

> samconfig.toml stores deployment parameters

### Technology and requirements: Prerequisites

> .NET 10 SDK Azure

### Limitations and security: Security

> See SECURITY.md for production

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 17,484 |
| HCL | 9,452 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- AzureFunctionsToAwsLambda.sln (capture: captured)
- src/AwsLambda.Tests/AwsLambda.Tests.csproj (capture: captured)
- src/AwsLambda/AwsLambda.csproj (capture: captured)
- src/AzureFunctions.Tests/AzureFunctions.Tests.csproj (capture: captured)
- src/AzureFunctions/AzureFunctions.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-07-20T15:20:32Z
- Last pushed: 2026-07-20T07:29:40Z
- Topics: azure-functions, dotnet-10, lambda-functions

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-azure-functions-to-aws-lambda)
- [README](https://github.com/aws-samples/sample-azure-functions-to-aws-lambda/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-azure-functions-to-aws-lambda/issues)
- [Releases](https://github.com/aws-samples/sample-azure-functions-to-aws-lambda/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
