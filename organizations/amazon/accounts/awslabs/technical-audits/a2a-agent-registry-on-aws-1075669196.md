# awslabs/a2a-agent-registry-on-aws

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/a2a-agent-registry-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:12:02+00:00

## Project purpose

---

## Why this project is used

Scalable agent registry for AI agents using A2A protocol AgentCard with semantic search. AWS serverless (Lambda, S3 Vectors, Bedrock). Python SDK & React Web UI.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Dockerfile, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @a2a-js/sdk, @anthropic-ai/sdk, @aws-amplify/auth, @aws-amplify/core, @aws-cdk/aws-lambda-python-alpha, @aws-crypto/sha256-js, @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/credential-providers, @aws-sdk/protocol-http, @aws-sdk/signature-v4, @cdklabs/generative-ai-cdk-constructs, @cloudscape-design/components, @cloudscape-design/global-styles, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/node, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, a2a-sdk, aws-amplify, aws-cdk, aws-cdk-lib, boto3, cdk-nag, concurrently, constructs, cors, eslint, express, jest, js-cookie, node-fetch, react, react-dom, react-router-dom, react-scripts, requests, requests-aws4auth, serve, source-map-support, ts-jest, ts-node, typescript, web-vitals
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: infrastructure/bin/app.ts, client/src/agent_registry_client/__init__.py, client/src/agent_registry_client/client.py, client/src/agent_registry_client/exceptions.py

## Setup and usage

No setup information established.

## Limitations and caveats

- 🔒 Security Model: The registry has no fine-grained access control. Every authenticated user (Cognito Web UI user or IAM principal with execute-api:Invoke) acts as an admin and can create, update, update health of, and delete any agent. Agents are not scoped to the user who registered them.

## Evidence and provenance

- README: https://github.com/awslabs/a2a-agent-registry-on-aws/blob/main/README.md
- README SHA: ea9279070de9523ac3469c4a28882b11fef43435
- Manifests: client/pyproject.toml, infrastructure/package.json, integration_test/pyproject.toml, lambda/requirements.txt, web-ui/Dockerfile, web-ui/package.json
- Sampled source files: infrastructure/bin/app.ts, client/src/agent_registry_client/__init__.py, client/src/agent_registry_client/client.py, client/src/agent_registry_client/exceptions.py
- Git tree state: captured
- Evidence fingerprint: c6346500ab0bd7b88ed10573c912fda78ac914e6433c2a5b4f0c680823fa69b0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
