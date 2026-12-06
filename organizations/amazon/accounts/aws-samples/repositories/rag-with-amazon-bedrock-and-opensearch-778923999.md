# aws-samples/rag-with-amazon-bedrock-and-opensearch

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/rag-with-amazon-bedrock-and-opensearch](https://github.com/aws-samples/rag-with-amazon-bedrock-and-opensearch)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/rag-with-amazon-bedrock-and-opensearch/blob/main/README.md)
- README blob SHA: 44b877d54591ba6330b6041c2d263d0d22c4f3ba
- README bytes captured: 26771
- README truncated at capture limit: False
- Repository ID: 778923999
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Opinionated sample on how to build and deploy a RAG application with Amazon Bedrock and OpenSearch

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:09:05+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt pip install -r requirements.txt

### README headings

- RAG with Amazon Bedrock and OpenSearch
- Architecture
- Short note on vector data stores
- OpenSearch orchestration
- Short note on Embeddings
- Deploying the app
- Pre-requisites
- Create a self-signed SSL certificate
- Define the domain name for the Cognito hosted UI [Optional]
- Install dependencies (if not already done)
- Bootstrap CDK environment (if not already done)
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Set environment variable (if you are on an M1/M2 Mac)
- Deploy the BaseInfraStack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Upload the OpenAI API key to Secrets Manager
- Deploy the TestCompute Stack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Deploy the OpenSearch stack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Deploy the OpenSearch Update Stack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Deploy the RAG App Stack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Add some PDF documents to the knowledgebase S3 Bucket
- Testing the RAG App
- Miscellaneous notes / technical hiccups / recommendations
- Generic CDK instructions
- Useful commands

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: install requirements

> pip install -r requirements.txt

### Technology and requirements: install requirements

> pip install -r requirements.txt

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 65,713 |
| TypeScript | 31,840 |
| JavaScript | 1,898 |
| Dockerfile | 565 |
| Shell | 133 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- rag-app/Dockerfile (capture: captured)
- rag-app/requirements.txt (capture: captured) — dependency clues: anthropic, boto3, langchain, langchain-community, langchain-openai, openai, opensearch-py, streamlit, tiktoken, toml, unstructured
- lambda/aoss-update/Dockerfile (capture: captured)
- lambda/aoss-update/requirements.txt (capture: captured) — dependency clues: langchain, langchain-community, langchain-openai, numpy, openai, opensearch-py, unstructured
- lambda/pdf-processor/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 60
- Forks at capture: 12
- Last updated: 2026-10-17T08:43:49Z
- Last pushed: 2026-04-05T23:54:43Z
- Topics: aws, aws-lambda, bedrock, cdk, cognito, docker, ec2-instance, ecs-fargate, elbv2, https, langchain, openai, opensearch, python3, rag, s3-bucket, secrets-manager, ssl-certificate, typescript

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/rag-with-amazon-bedrock-and-opensearch)
- [README](https://github.com/aws-samples/rag-with-amazon-bedrock-and-opensearch/blob/main/README.md)
- [Issues](https://github.com/aws-samples/rag-with-amazon-bedrock-and-opensearch/issues)
- [Releases](https://github.com/aws-samples/rag-with-amazon-bedrock-and-opensearch/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
