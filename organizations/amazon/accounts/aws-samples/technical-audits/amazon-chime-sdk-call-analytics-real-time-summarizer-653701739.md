# aws-samples/amazon-chime-sdk-call-analytics-real-time-summarizer

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-chime-sdk-call-analytics-real-time-summarizer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:29:22+00:00

## Project purpose

In this demo we see how to create a near real-time call summarizer using the Amazon Chime SDK call analytics and a Cohere Large Language Model (LLM). In order to provide results as quickly as possible, this demo will use the real-time Amazon Transcribe feature of Amazon Chime SDK call analytics. This will allow us to produce a transcript of the call almost immediately after the call is completed. With this transcription, we can invoke an LLM via Amazon Bedrock. In this example, the default prompt used is What is the customer calling about and what are the next steps? so that we can generate a summary of the call that can be used almost immediately by an agent as part of their post-call wrap up.

## Why this project is used

In this demo we see how to create a near real-time call summarizer using the Amazon Chime SDK call analytics and a Cohere Large Language Model (LLM). In order to provide results as quickly as possible, this demo will use the real-time Amazon Transcribe feature of Amazon Chime SDK call analytics. This will allow us to produce a transcript of the call almost immediately after the call is completed. With this transcription, we can invoke an LLM via Amazon Bedrock. In this example, the default prompt used is What is the customer calling about and what are the next steps? so that we can generate a summary of the call that can be used almost immediately by an agent as part of their post-call wrap up.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, Shell, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-apigatewayv2-alpha, @aws-cdk/aws-apigatewayv2-integrations-alpha, @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-dynamodb, @aws-sdk/client-sagemaker, @aws-sdk/util-dynamodb, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/aws-lambda, @types/node, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-lambda, boto3, cdk-amazon-chime-resources, constructs, css-loader, dotenv, dotenv-webpack, esbuild, eslint, eslint-import-resolver-typescript, eslint-plugin-import, html-webpack-plugin, projen, react, react-dom, style-loader, ts-loader, ts-node, typescript, webpack, webpack-cli, webpack-dev-server
- Build/package tools: npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/resources/kdsConsumer/index.ts, src/server.ts, src/amazon-chime-sdk-call-analytics-real-time-summarizer.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-chime-sdk-call-analytics-real-time-summarizer/blob/main/README.md
- README SHA: 13d774ad56f31ce664d1d0e59e87f2f36b3f2393
- Manifests: package.json, src/resources/summarizer/pyproject.toml, src/resources/summarizer/requirements.txt, src/resources/server/assets/site/package.json
- Sampled source files: src/index.ts, src/resources/kdsConsumer/index.ts, src/server.ts, src/amazon-chime-sdk-call-analytics-real-time-summarizer.ts
- Git tree state: captured
- Evidence fingerprint: 4edef54d339dd70f1d317761502a3d36b91ed47ccf8ddc99d449bde41de80ea0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
