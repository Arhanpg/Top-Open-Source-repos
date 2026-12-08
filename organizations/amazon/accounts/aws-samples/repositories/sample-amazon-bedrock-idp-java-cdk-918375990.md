# aws-samples/sample-amazon-bedrock-idp-java-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-bedrock-idp-java-cdk](https://github.com/aws-samples/sample-amazon-bedrock-idp-java-cdk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-bedrock-idp-java-cdk/blob/main/README.md)
- README blob SHA: 6e3125a4fd8bd86bf4c9b87cf219f69308ab02a5
- README bytes captured: 6342
- README truncated at capture limit: False
- Repository ID: 918375990
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project demonstrates how to use Amazon Bedrock to extract data from documents and images using your LLM of choice.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:42:53+00:00

### Short excerpt (up to 300 words)

> Clone this repository and Below are the services

### README headings

- Amazon Bedrock IDP using Java CDK
- Architecture
- Deploy using AWS CDK
- Pre-requisites
- Installation
- Build
- Deployment
- CDK deployment:
- Verify
- Bedrock IDP Process
- Step 1: Enable the Bedrock Model Access
- Step 2: Upload your documents to S3 Bucket
- Step 3: Update your extraction prompt in Parameter Store created by CDK
- Step 4: Confirm the DynamoDB Tables created by CDK
- Step 5: Execute the AWS Step Function for BedrockIDP Process
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> Clone this repository and

### Architecture and design: Architecture

> Below are the services

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 41,694 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: commons-beanutils, commons-codec, guava, license-maven-plugin, sample-amazon-bedrock-idp-java-cdk
- BedrockIDPFunction/pom.xml (capture: captured) — dependency clues: BedrockIDPFunction, apache-client, aws-lambda-java-core, aws-lambda-java-events, aws-lambda-java-log4j2, bedrockdataautomationruntime, bedrockruntime, bom, commons-codec, commons-io, commons-lang3, dynamodb, dynamodb-enhanced, gson, jackson-databind, log4j-core, maven-shade-plugin, pdfbox, s3, sample-amazon-bedrock-idp-java-cdk
- Infra/pom.xml (capture: captured) — dependency clues: Infra, aws-cdk-lib, cdknag, constructs, exec-maven-plugin, junit-jupiter, maven-compiler-plugin, sample-amazon-bedrock-idp-java-cdk

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 3
- Last updated: 2026-06-25T06:29:27Z
- Last pushed: 2026-12-04T03:47:26Z
- Topics: amazon-bedrock, amazon-bedrock-converse-api, amazon-s3, aws, aws-lambda, aws-lambda-java, aws-step-functions, cdk-examples, java

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-bedrock-idp-java-cdk)
- [README](https://github.com/aws-samples/sample-amazon-bedrock-idp-java-cdk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-bedrock-idp-java-cdk/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-bedrock-idp-java-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
