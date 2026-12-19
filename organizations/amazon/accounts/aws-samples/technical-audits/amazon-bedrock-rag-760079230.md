# aws-samples/amazon-bedrock-rag

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-bedrock-rag
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:35:33+00:00

## Project purpose

Retrieval-Augmented Generation (RAG) is the process of optimizing the output of a large language model, so it references an authoritative knowledge base outside of its training data sources before generating a response. Large Language Models (LLMs) are trained on vast volumes of data and use billions of parameters to generate original output for tasks like answering questions, translating languages, and completing sentences. RAG extends the already powerful capabilities of LLMs to specific domains or an organization's internal knowledge base, all without the need to retrain the model. It is a cost-effective approach to improving LLM output so it remains relevant, accurate, and useful in various contexts. Learn more about RAG here.

## Why this project is used

Fully managed RAG solution implemented using Knowledge Bases for Amazon Bedrock

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-bedrock-agent, @babel/plugin-proposal-private-property-in-object, @cdklabs/generative-ai-cdk-constructs, @emotion/react, @emotion/styled, @middy/core, @middy/http-header-normalizer, @middy/http-json-body-parser, @middy/util, @mui/icons-material, @mui/material, @types/jest, @types/node, @types/uuid, aws-cdk, aws-cdk-lib, aws-sdk, constructs, jest, react, react-dom, react-scripts, source-map-support, ts-jest, ts-node, typescript, uuid, web-vitals
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: frontend/src/App.js, frontend/src/index.js, backend/lambda/crawl/index.js, backend/lambda/dataSource/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security checks: - npm audit is used to confirm there are no vulnerabilities.
- Security checks: - SonarQube is used in VS Code to confirm there are no problems detected in the codebase.
- Security checks: - Amazon Q Developer project scan is run to confirm there are no vulnerabilities in the codebase.
- Security checks: - S3 bucket created in this project is setup to enforce ssl requests only and encrypt data at rest.
- Security checks: - S3 bucket is setup to block public access.
- Security checks: - API Gateway is setup with AWS Web Application Firewall to allow requests from a specific IP address only.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-bedrock-rag/blob/main/README.md
- README SHA: 9a11a218c8af21b47abb6541abb8cf6916553d41
- Manifests: backend/package.json, frontend/package.json, backend/lambda/dataSource/package.json
- Sampled source files: frontend/src/App.js, frontend/src/index.js, backend/lambda/crawl/index.js, backend/lambda/dataSource/index.js
- Git tree state: captured
- Evidence fingerprint: 83811baac46611586fb999b85339c315d04bf55832f7719dc11138e4dbf4dbcb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
