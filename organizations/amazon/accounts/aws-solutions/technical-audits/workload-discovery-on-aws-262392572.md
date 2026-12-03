# aws-solutions/workload-discovery-on-aws

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/workload-discovery-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:27:16+00:00

## Project purpose

**Notice of discontinuation: Workload Discovery on AWS is no longer available. We encourage customers to explore using Amazon CloudWatch Application Map and AWS DevOps Agent to discover, visualize, and explain workloads on AWS.**

## Why this project is used

Workload Discovery on AWS is a solution to visualize AWS Cloud workloads. With it you can build, customize, and share architecture diagrams of your workloads based on live data from AWS. The solution maintains an inventory of the AWS resources across your accounts and regions, mapping their relationships and displaying them in the user interface.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Python, Shell, TypeScript, Mermaid, HTML, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/graphql-docs-generator, @aws-amplify/ui-react, @aws-lambda-powertools/logger, @aws-sdk/client-api-gateway, @aws-sdk/client-appsync, @aws-sdk/client-bedrock, @aws-sdk/client-bedrock-agent, @aws-sdk/client-config-service, @aws-sdk/client-dynamodb-streams, @aws-sdk/client-ec2, @aws-sdk/client-ecs, @aws-sdk/client-eks, @aws-sdk/client-elastic-load-balancing, @aws-sdk/client-elastic-load-balancing-v2, @aws-sdk/client-glue, @aws-sdk/client-iam, @aws-sdk/client-lambda, @aws-sdk/client-mediaconnect, @aws-sdk/client-opensearch, @aws-sdk/client-opensearchserverless, @aws-sdk/client-organizations, @aws-sdk/client-service-catalog-appregistry, @aws-sdk/client-sns, @aws-sdk/client-sts, @aws-sdk/credential-providers, @aws-sdk/util-arn-parser, @aws-sdk/util-utf8-browser, @cloudscape-design/collection-hooks, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @react-hookz/web, @smithy/util-retry, @supercharge/promise-pool, @tanstack/react-query, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @uiw/react-json-view, @vitejs/plugin-react, @vitest/browser-playwright, @vitest/coverage-v8, ajv, amplify-graphql-docs-generator, async-retry, aws-amplify, aws-sdk-client-mock, aws4, chai, crypto-js, currency-symbol-map, cytoscape, cytoscape-cola, cytoscape-expand-collapse, cytoscape-fcose, cytoscape-grid-guide, dayjs, eslint, eslint-plugin-header, eslint-plugin-react, eslint-plugin-react-hooks, file-saver, filefy, iterare, jmespath, js-file-download, jsdom, lodash.curry, lodash.forown, lodash.isobject, msw, node-fetch, object-hash, p-limit, p-throttle, playwright, prettier, ramda, randomcolor, react, react-dom, react-error-boundary, react-papaparse, react-router, sass, sinon, svgcanvas, tsup, ua-parser-js, undici, valid-filename, vite, vite-plugin-eslint2, vite-plugin-svgr, vitest, vitest-browser-react, winston, yaml-cfn
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/backend/functions/cost-parser/src/index.js, source/backend/functions/metrics/src/index.ts, source/backend/functions/opensearch-setup/src/index.js, source/frontend/src/cytoscape/plugins/svg/index.js

## Setup and usage

- Installation: Workload Discovery is deployed to your account using an AWS CloudFormation template and should take approximately 30
- Installation: minutes to deploy. See the deployment guide
- Installation: for instructions, and the cost overview
- Installation: to learn about costs.
- Usage: A web interface is included with Workload Discovery. Refer to the documentation
- Usage: to learn how to use the application.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/workload-discovery-on-aws/blob/main/README.md
- README SHA: 4b9da5bb9904e246a8682328e1de2de8d31a3b3e
- Manifests: source/e2e/package.json, source/frontend/package.json, source/backend/discovery/Dockerfile, source/backend/discovery/package.json, source/sdk/js/package.json, source/backend/functions/account-import-templates-api/package.json
- Sampled source files: source/backend/functions/cost-parser/src/index.js, source/backend/functions/metrics/src/index.ts, source/backend/functions/opensearch-setup/src/index.js, source/frontend/src/cytoscape/plugins/svg/index.js
- Git tree state: captured
- Evidence fingerprint: 337fe0fee2b8ea1629421d8bc2fc677628cff96ea6f1d8874eedaf2e1d778ee2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
