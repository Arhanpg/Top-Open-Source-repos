# aws-samples/sample-automated-handout-notes-with-bedrock-data-automation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-automated-handout-notes-with-bedrock-data-automation](https://github.com/aws-samples/sample-automated-handout-notes-with-bedrock-data-automation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-automated-handout-notes-with-bedrock-data-automation/blob/main/README.md)
- README blob SHA: b37e39f737fc92b7c124b10435677556a97089c6
- README bytes captured: 6033
- README truncated at capture limit: False
- Repository ID: 963396036
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:08:00+00:00

### Short excerpt (up to 300 words)

> The following architecture shows Run the following commands The solution uses the

### README headings

- Automate the creation of handout notes for educators using Amazon Bedrock Data Automation
- Solution overview
- Deployment prerequisites
- Deploying the solution
- Using the solution
- Deleting the solution
- Creating the Lambda ZIP deployment for the Screenshot generation Lambda
- Creating the Lambda layer of the Handout generation Lambda
- Step 1: Install Docker (if not pre-installed)
- Step 2: Create the Dockerfile
- Use the Python 3.13 Lambda base image
- Set a working directory
- Install zip utility using microdnf
- Install python-pptx and dependencies
- Package the layer in a ZIP format
- Final command to output the ZIP file to the host
- Step 3: Build the Docker image

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution overview

> The following architecture shows

### Getting started and usage: Step 1: Install Docker (if not pre-installed)

> Run the following commands

### Technology and requirements: Deployment prerequisites

> The solution uses the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 19,025 |
| TypeScript | 14,403 |
| Shell | 1,851 |
| JavaScript | 1,099 |
| Makefile | 577 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- package.json (capture: captured) — dependency clues: @aws-cdk/aws-lambda, @aws-cdk/aws-stepfunctions, @aws-cdk/aws-stepfunctions-tasks, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, dotenv, jest, ts-jest, ts-node, typescript
- lambda/createHandouts/requirements.txt (capture: captured) — dependency clues: boto3
- lambda/improveTranscription/requirements.txt (capture: captured) — dependency clues: boto3
- lambda/matchSegments/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2025-10-29T00:53:16Z
- Last pushed: 2025-11-18T09:42:36Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-automated-handout-notes-with-bedrock-data-automation)
- [README](https://github.com/aws-samples/sample-automated-handout-notes-with-bedrock-data-automation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-automated-handout-notes-with-bedrock-data-automation/issues)
- [Releases](https://github.com/aws-samples/sample-automated-handout-notes-with-bedrock-data-automation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
