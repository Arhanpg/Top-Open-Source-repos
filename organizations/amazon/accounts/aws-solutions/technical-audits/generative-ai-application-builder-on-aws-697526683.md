# aws-solutions/generative-ai-application-builder-on-aws

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/generative-ai-application-builder-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T15:07:25+00:00

## Project purpose

> [!IMPORTANT] > **Retirement notice:** Generative AI Application Builder on AWS will be retired on **February 28, 2027**. > > Since the launch of this solution, AWS has significantly expanded its native generative AI capabilities. You can now build and scale generative AI applications using Bedrock Knowledge Bases, Bedrock Prompt Management, and other built-in service features via Amazon Bedrock and Amazon Bedrock AgentCore. More information is available in the Amazon Bedrock documentation. > > On February 28, 2027, AWS support for Generative AI Application Builder on AWS will end, and this GitHub repository will be archived. You will no longer be able to deploy Generative AI Application Builder on AWS via the CloudFormation template within the AWS Console after this date. > > **Existing deployments will continue to run.** If you have deployed the solution by cloning this GitHub reposit

## Why this project is used

Generative AI Application Builder on AWS facilitates the development, rapid experimentation, and deployment of generative artificial intelligence (AI) applications without requiring deep experience in AI. The solution includes integrations with Amazon Bedrock and its included LLMs, such as Amazon Titan, and pre-built connectors for 3rd-party LLMs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, JavaScript, Shell, SCSS, Dockerfile, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/core, @aws-amplify/ui-react, @aws-sdk/util-arn-parser, @aws-solutions-constructs/aws-apigateway-lambda, @aws-solutions-constructs/aws-apigatewayv2websocket-sqs, @aws-solutions-constructs/aws-cloudfront-s3, @aws-solutions-constructs/aws-constructs-factories, @aws-solutions-constructs/aws-lambda-dynamodb, @aws-solutions-constructs/aws-sqs-lambda, @aws-solutions-constructs/aws-wafwebacl-apigateway, @aws-solutions-constructs/core, @cloudscape-design/chat-components, @cloudscape-design/code-view, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @cloudscape-design/test-utils-core, @reduxjs/toolkit, @tanstack/react-query, @tanstack/react-query-devtools, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/lodash, @types/mock-fs, @types/node, @types/npmlog, @types/react, @types/react-dom, @types/react-test-renderer, @types/sinon, @types/uuid, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, @vitejs/plugin-react-swc, @vitest/coverage-v8, ace-builds, aws-amplify, aws-cdk, aws-cdk-lib, aws-opentelemetry-distro, bedrock-agentcore, bootstrap, boto3, cdk, cdk-nag, constructs, eslint, eslint-config-prettier, eslint-plugin-header, eslint-plugin-import, eslint-plugin-jsdoc, eslint-plugin-n, eslint-plugin-node, eslint-plugin-prettier, eslint-plugin-promise, eslint-plugin-react-hooks, eslint-plugin-react-refresh, file-loader, gaab-strands-common, i18next, i18next-browser-languagedetector, identity-obj-proxy, jest, jsdom, jsonschema, lodash, mcp, mock-fs, msw, node-fetch, npmlog, patch-package, pip, portfinder, prettier, pydantic, react, react-bootstrap, react-dom, react-i18next, react-markdown, react-redux, react-router-dom, react-test-renderer, react-use-websocket, remark-gfm, remark-math, sass, sass-loader, setuptools, source-map-support, strands-agents, strands-agents-tools, ts-jest, ts-node, typescript, uuid, vite, vite-tsconfig-paths, vitest, wheel
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deployment/ecr/gaab-strands-agent/src/main.py, deployment/ecr/gaab-strands-workflow-agent/src/main.py, source/infrastructure/lib/api/model-schema/index.ts, source/ui-chat/src/__tests__/server.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/generative-ai-application-builder-on-aws/blob/main/README.md
- README SHA: 18cb66d82badbe2ed22338a8b8e51bbdc8bcef26
- Manifests: deployment/cdk-solution-helper/package.json, source/infrastructure/package.json, source/ui-chat/package.json, source/ui-deployment/package.json, deployment/ecr/gaab-strands-agent/Dockerfile, deployment/ecr/gaab-strands-agent/pyproject.toml
- Sampled source files: deployment/ecr/gaab-strands-agent/src/main.py, deployment/ecr/gaab-strands-workflow-agent/src/main.py, source/infrastructure/lib/api/model-schema/index.ts, source/ui-chat/src/__tests__/server.ts
- Git tree state: captured
- Evidence fingerprint: a7c2dd0826439e07166e293cfdb3351e675bed36d94614214fd6fce914ca048f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
