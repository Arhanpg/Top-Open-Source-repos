# awslabs/backstage-plugins-for-aws

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/backstage-plugins-for-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:46:32+00:00

## Project purpose

Welcome to the AWS plugins for Backstage project! The goal of this project is to provide granular, composable plugins for backstage.io that integrate to various AWS services, as well as providing utility functions to make it easier to create custom plugins.

## Why this project is used

AWS plugins for Backstage

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Dockerfile, HTML, Shell, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws/amazon-ecr-plugin-for-backstage, @aws/amazon-ecr-plugin-for-backstage-backend, @aws/amazon-ecs-plugin-for-backstage, @aws/amazon-ecs-plugin-for-backstage-backend, @aws/aws-codebuild-plugin-for-backstage, @aws/aws-codebuild-plugin-for-backstage-backend, @aws/aws-codepipeline-plugin-for-backstage, @aws/aws-codepipeline-plugin-for-backstage-backend, @aws/aws-core-plugin-for-backstage-scaffolder-actions, @aws/aws-securityhub-plugin-for-backstage, @aws/aws-securityhub-plugin-for-backstage-backend, @aws/cost-insights-plugin-for-backstage, @aws/cost-insights-plugin-for-backstage-backend, @aws/genai-plugin-for-backstage, @aws/genai-plugin-for-backstage-backend, @aws/genai-plugin-langgraph-agent-for-backstage, @backstage-community/plugin-cost-insights, @backstage-community/plugin-github-actions, @backstage-community/plugin-tech-radar, @backstage/app-defaults, @backstage/backend-defaults, @backstage/backend-plugin-api, @backstage/catalog-client, @backstage/catalog-model, @backstage/cli, @backstage/cli-defaults, @backstage/config, @backstage/core-app-api, @backstage/core-components, @backstage/core-plugin-api, @backstage/e2e-test-utils, @backstage/integration-react, @backstage/plugin-api-docs, @backstage/plugin-app-backend, @backstage/plugin-auth-backend, @backstage/plugin-auth-backend-module-guest-provider, @backstage/plugin-auth-node, @backstage/plugin-catalog, @backstage/plugin-catalog-backend, @backstage/plugin-catalog-backend-module-scaffolder-entity-model, @backstage/plugin-catalog-common, @backstage/plugin-catalog-graph, @backstage/plugin-catalog-import, @backstage/plugin-catalog-react, @backstage/plugin-mcp-actions-backend, @backstage/plugin-org, @backstage/plugin-permission-common, @backstage/plugin-permission-node, @backstage/plugin-permission-react, @backstage/plugin-proxy-backend, @backstage/plugin-scaffolder, @backstage/plugin-scaffolder-backend, @backstage/plugin-search, @backstage/plugin-search-backend, @backstage/plugin-search-backend-module-catalog, @backstage/plugin-search-backend-module-pg, @backstage/plugin-search-backend-module-techdocs, @backstage/plugin-search-backend-node, @backstage/plugin-search-react, @backstage/plugin-techdocs, @backstage/plugin-techdocs-backend, @backstage/plugin-techdocs-module-addons-contrib, @backstage/plugin-techdocs-react, @backstage/plugin-user-settings, @backstage/test-utils, @backstage/theme, @backstage/ui, @jest/environment-jsdom-abstract, @material-ui/core, @material-ui/icons, @playwright/test, @spotify/prettier-config, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/dockerode, @types/jest, @types/license-checker, @types/node, @types/react-dom, app, aws-cdk, aws-cdk-lib, better-sqlite3, concurrently, constructs, cross-env, dockerode, express, express-promise-router, history, jest, jsdom, lerna, license-checker, lint-staged, node-gyp, pg, prettier, react, react-dom, react-router, react-router-dom, source-map-support, ts-jest, ts-node, typescript, winston
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/app/src/components/Root/index.ts, packages/backend/src/index.ts, plugins/codebuild/backend/src/index.ts, plugins/codebuild/backend/src/service/index.ts

## Setup and usage

- Usage: To understand how to start using these plugins in your Backstage environment please see the Getting Started guide.
- Usage: For detailed documentation regarding each plugin please see below:
- Usage: | Plugin | Documentation | Description |
- Usage: | ------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
- Usage: | Scaffolder actions | Link | Custom scaffolder actions related to AWS services. |
- Usage: | Amazon ECS | Link | Shows information related to Amazon Elastic Container Service services and tasks. |
- Usage: | Amazon ECR | Link | Shows information related to Amazon Elastic Container Registry repositories and images. |
- Usage: | AWS CodePipeline | Link | Show the status of AWS CodePipeline pipelines on the entity page. |

## Limitations and caveats

- Security: For information about contributing and reporting security issues, see CONTRIBUTING.

## Evidence and provenance

- README: https://github.com/awslabs/backstage-plugins-for-aws/blob/main/README.md
- README SHA: 6091fa8aaca09ffdad4d2358c4d94489c3e307fd
- Manifests: package.json, examples/cdk/package.json, packages/app/package.json, packages/backend/Dockerfile, packages/backend/package.json, examples/template/content/package.json
- Sampled source files: packages/app/src/components/Root/index.ts, packages/backend/src/index.ts, plugins/codebuild/backend/src/index.ts, plugins/codebuild/backend/src/service/index.ts
- Git tree state: captured
- Evidence fingerprint: 03afee36faafda17ff4bce0c735d088d3e4cea1d05cc4ebf93edc7933b047ea8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
