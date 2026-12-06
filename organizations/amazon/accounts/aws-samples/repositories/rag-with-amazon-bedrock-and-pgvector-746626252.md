# aws-samples/rag-with-amazon-bedrock-and-pgvector

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/rag-with-amazon-bedrock-and-pgvector](https://github.com/aws-samples/rag-with-amazon-bedrock-and-pgvector)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/rag-with-amazon-bedrock-and-pgvector/blob/main/README.md)
- README blob SHA: 6c570bd918d5abb7aeb780b322e356a93b4c8bba
- README bytes captured: 30331
- README truncated at capture limit: False
- Repository ID: 746626252
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Opinionated sample on how to build/deploy a RAG web app on AWS powered by Amazon Bedrock and PGVector (on Amazon RDS)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:09:29+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt pip install -r requirements.txt

### README headings

- RAG with Amazon Bedrock and PGVector on Amazon RDS
- Architecture
- Short note on vector data stores
- PGVector orchestration
- Short note on Embeddings
- Deploying the app
- Pre-requisites
- Create a self-signed SSL certificate
- Define the domain name for the Cognito hosted UI
- Install dependencies (if not already done)
- Bootstrap CDK environment (if not already done)
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Set environment variable (if you are on an M1/M2 Mac)
- Deploy the BaseInfraStack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Upload the OpenAI API key to Secrets Manager
- Deploy the RDS Stack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Deploy the DDL Source Stack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Deploy the RDS DDL Automation Stack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Deploy the PGVector Update Stack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Deploy the RAG App Stack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- [Optional] Deploy the TestCompute Stack
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Add some PDF documents to the knowledgebase S3 Bucket
- install postgresql (if not done already)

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
| Python | 88,239 |
| TypeScript | 35,405 |
| JavaScript | 2,542 |
| Dockerfile | 1,917 |
| Shell | 133 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- rag-app/Dockerfile (capture: captured)
- rag-app/requirements.txt (capture: captured) — dependency clues: anthropic, boto3, langchain, openai, pgvector, psycopg2-binary, streamlit, tiktoken, toml
- lambda/pdf-processor/Dockerfile (capture: captured)
- lambda/pdf-processor/requirements.txt (capture: captured) — dependency clues: pypdf
- lambda/pgvector-update/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 102
- Forks at capture: 19
- Last updated: 2026-09-14T23:17:04Z
- Last pushed: 2025-10-07T11:42:48Z
- Topics: ai, aws, aws-lambda, bedrock, cdk, cognito, docker, ecs-fargate, elbv2, gen-ai, langchain, openai, pgvector, python3, rag, rds-postgres, secrets-manager, typescript

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/rag-with-amazon-bedrock-and-pgvector)
- [README](https://github.com/aws-samples/rag-with-amazon-bedrock-and-pgvector/blob/main/README.md)
- [Issues](https://github.com/aws-samples/rag-with-amazon-bedrock-and-pgvector/issues)
- [Releases](https://github.com/aws-samples/rag-with-amazon-bedrock-and-pgvector/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
