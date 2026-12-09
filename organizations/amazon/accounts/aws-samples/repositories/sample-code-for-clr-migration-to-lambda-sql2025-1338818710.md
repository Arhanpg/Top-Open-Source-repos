# aws-samples/sample-code-for-clr-migration-to-lambda-sql2025

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-for-clr-migration-to-lambda-sql2025](https://github.com/aws-samples/sample-code-for-clr-migration-to-lambda-sql2025)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-for-clr-migration-to-lambda-sql2025/blob/main/README.md)
- README blob SHA: f8c3e11673e3f6b463483954cc8ffa95c09ca734
- README bytes captured: 20402
- README truncated at capture limit: False
- Repository ID: 1338818710
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Migrate SQL CLR assemblies to AWS Lambda on Amazon RDS for SQL Server 2025

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:02:48+00:00

### Short excerpt (up to 300 words)

> The API key authenticates Amazon RDS for SQL An Amazon RDS for See CONTRIBUTING for more

### README headings

- Migrate SQL CLR assemblies to AWS Lambda on Amazon RDS for SQL Server 2025
- Background
- Architecture
- Repository layout
- Prerequisites
- Walkthrough
- (Optional) Reproduce the CLR failure on SQL Server 2016 first
- 1. Build the Lambda package
- 2. Create the Lambda function
- Option A — Console
- Option B — AWS CLI
- 2.1 Create the Lambda execution role
- 2.2 Attach the basic execution policy (CloudWatch Logs)
- 2.3 Create the function from the ZIP built in Step 1
- Handler format (both options)
- Verify the function in isolation
- 3. Create the REST API
- Option A — Console
- Option B — AWS CLI
- 3.1 Create the REST API (Regional)
- 3.2 Get the root resource id ("/")
- 3.3 Create the /parse resource
- 3.4 Create the POST method with API key required
- 3.5 Wire POST to Lambda using proxy integration (AWS_PROXY)
- 3.6 Grant API Gateway permission to invoke the Lambda
- 3.7 Deploy to the "prod" stage
- 3.8 Your endpoint is:
- 4. Create an API key and usage plan
- Option A — Console
- Option B — AWS CLI

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 4. Create an API key and usage plan

> The API key authenticates

### Architecture and design: Architecture

> Amazon RDS for SQL

### Technology and requirements: Prerequisites

> An Amazon RDS for

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TSQL | 14,585 |
| C# | 10,709 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda/CsvParserLambda/CsvParserLambda.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-12T17:08:37Z
- Last pushed: 2026-10-12T17:08:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-for-clr-migration-to-lambda-sql2025)
- [README](https://github.com/aws-samples/sample-code-for-clr-migration-to-lambda-sql2025/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-for-clr-migration-to-lambda-sql2025/issues)
- [Releases](https://github.com/aws-samples/sample-code-for-clr-migration-to-lambda-sql2025/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
