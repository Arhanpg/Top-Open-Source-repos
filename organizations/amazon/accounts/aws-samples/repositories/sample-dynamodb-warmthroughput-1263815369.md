# aws-samples/sample-dynamodb-warmthroughput

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-dynamodb-warmthroughput](https://github.com/aws-samples/sample-dynamodb-warmthroughput)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-dynamodb-warmthroughput/blob/main/README.md)
- README blob SHA: fdd8edc865de4df41c7e7a490ae284e62db72428
- README bytes captured: 8925
- README truncated at capture limit: False
- Repository ID: 1263815369
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:40:01+00:00

### Short excerpt (up to 300 words)

> The application sends a AWS credentials must be

### README headings

- DynamoDB Warm Throughput — .NET Sample
- How It Works
- Prerequisites
- Project Structure
- Deployment Options
- Option 1: Local Testing
- Step 1: Generate sample data
- Step 2: Deploy the Data Stack
- Step 3: Build the console application
- Step 4: Run without warm throughput (shows throttling)
- Step 5: Run with warm throughput (zero throttling)
- Step 6: View CloudWatch metrics
- Environment variable overrides
- Option 2: Lambda + Step Functions
- Step 1: Generate sample data (if not already done)
- Step 2: Deploy the Data Stack
- Step 3: Publish and package the Lambda function
- From the repository root
- Create the deployment zip
- Step 4: Deploy the Lambda Stack
- Step 5: Start the demo
- Step 6: View results
- CDK context overrides
- Cleanup
- Remove all stacks
- Destroy Lambda stack (if deployed) — must pass -c deployLambda=true
- Destroy Data stack (deletes DynamoDB table + S3 bucket)
- Manual cleanup (if stacks fail to delete)
- Delete the DynamoDB table
- Deregister auto scaling

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How It Works

> The application sends a

### Technology and requirements: Prerequisites

> AWS credentials must be

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 103,836 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- DynamoDbWarmThroughput.sln (capture: captured)
- infra/WarmThroughput.Cdk/WarmThroughput.Cdk.csproj (capture: captured)
- src/WarmThroughput.Console/WarmThroughput.Console.csproj (capture: captured)
- src/WarmThroughput.Core/WarmThroughput.Core.csproj (capture: captured)
- src/WarmThroughput.DynamoDB/WarmThroughput.DynamoDB.csproj (capture: captured)
- src/WarmThroughput.Lambda/WarmThroughput.Lambda.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-09T10:35:38Z
- Last pushed: 2026-06-09T10:31:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-dynamodb-warmthroughput)
- [README](https://github.com/aws-samples/sample-dynamodb-warmthroughput/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-dynamodb-warmthroughput/issues)
- [Releases](https://github.com/aws-samples/sample-dynamodb-warmthroughput/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
