# aws-samples/amazon-bedrock-knowledgebase-slackbot

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-bedrock-knowledgebase-slackbot
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:24:29+00:00

## Project purpose

This project deploys a Slack ChatBot integration to a managed RAG service provided by Amazon Bedrock Knowledge base. All resources are deployed and managed using the AWS Cloud Development Kit (CDK). In this solution, an AWS API Gateway and AWS Lambda provide an interface to an Amazon Bedrock Knowledge base consisting of a vector database using AWS Opensearch serverless (AOSS) and an AOSS index via a custom resource.

## Why this project is used

This project deploys a Slack ChatBot integration to a managed RAG service provided by Amazon Bedrock Knowledge base. All resources are deployed and managed using the AWS Cloud Development Kit (CDK). In this solution, an AWS API Gateway and AWS Lambda provide an interface to an Amazon Bedrock Knowledge base consisting of a vector database using AWS Opensearch serverless (AOSS) and an AOSS index via a custom resource.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @cdklabs/generative-ai-cdk-constructs, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, slack-bolt, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/amazon-bedrock-knowledgebase-slackbot-stack.ts, bin/amazon-bedrock-knowledgebase-slackbot.ts, jest.config.js, lambda/BedrockKbSlackbotFunction/index.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See Security Issue Notifications for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-bedrock-knowledgebase-slackbot/blob/main/README.md
- README SHA: 28976cca50add5cb5ec56a71d445079fdc2dcfb3
- Manifests: package.json, lambda/BedrockKbSlackbotFunction/requirements.txt
- Sampled source files: lib/amazon-bedrock-knowledgebase-slackbot-stack.ts, bin/amazon-bedrock-knowledgebase-slackbot.ts, jest.config.js, lambda/BedrockKbSlackbotFunction/index.py
- Git tree state: captured
- Evidence fingerprint: 856f6b2e49f012b716a053bdf99686a33931e3f45517d4ca9c6343bbe28fff6b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
