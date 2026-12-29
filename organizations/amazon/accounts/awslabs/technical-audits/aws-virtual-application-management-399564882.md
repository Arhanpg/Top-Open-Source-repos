# awslabs/aws-virtual-application-management

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-virtual-application-management
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T10:10:45+00:00

## Project purpose

VAM enables automation of AppStream images and helps manage AppStream fleets and stacks.

## Why this project is used

A solution designed to automate the curation of Amazon AppStream 2.0 Images and allows administrators to create an application repository.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, CSS, PowerShell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-ee/appstream-image-builder-assembly, @aws-ee/base-assembly, @aws-ee/base-assembly-tasks, @aws-ee/base-auth-cognito-assembly, @aws-ee/base-auth-cognito-serverless-commands, @aws-ee/base-cicd-assembly, @aws-ee/base-controllers, @aws-ee/base-post-deployment-assembly, @aws-ee/base-rest-api-assembly, @aws-ee/base-script-utils, @aws-ee/base-serverless-settings-helper, @aws-ee/base-serverless-solution-commands, @aws-ee/base-services, @aws-ee/base-services-container, @aws-ee/base-ui-assembly, @aws-ee/base-ui-public-hosting-assembly, @aws-ee/base-workflow-assembly, @aws-ee/eventbridge-assembly, @aws-ee/main-assembly, @aws-ee/main-commands, @aws-ee/main-registry-docs, @aws-ee/main-services, @aws-ee/vam-api-assembly, @aws-ee/vam-sample-applications-assembly, @aws-ee/vam-silky-smooth-deployments-assembly, @aws-ee/vam-ui-assembly, @babel/cli, @babel/core, @babel/preset-env, @babel/runtime, @types/jest, eslint, eslint-config-airbnb, eslint-config-airbnb-base, eslint-config-prettier, eslint-import-resolver-node, eslint-plugin-import, eslint-plugin-jest, eslint-plugin-jsx-a11y, eslint-plugin-prettier, fast-check, fs-extra, husky, jest, jest-fast-check, jest-junit, js-yaml, lodash, prettier, pretty-quick, regenerator-runtime, request, request-promise-native, serverless, source-map-support
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: components/appstream-image-builder/packages/assembly/lib/index.js, components/appstream-image-builder/packages/post-deployment-steps/lib/index.js, components/appstream-image-builder/packages/workflow-steps/lib/index.js, components/base-auth-cognito/packages/assembly/lib/index.js

## Setup and usage

- Installation: In the optional section of the CloudFormation parameters, specify the parameters VpcId, SubnetIds,
- Installation: AdDomain, AdDomainName, Ou, DnsIpAddresses, DirectoryId, AppStreamServiceAccountSecretArn and
- Installation: ImageBuilderServiceAccountSecretArn. If any Active Directory parameters are not specified the solution
- Installation: will deploy an AWS Managed Microsoft Active Directory to use.
- Interactive Installation: Node.js v14.x or later is required.
- Interactive Installation: Before you can build this project, you need to install pnpm. Run the following command:
- Interactive Installation: $ npm install -g pnpm
- Interactive Installation: Clone with submodules or download and extract the code on your computer at some location.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-virtual-application-management/blob/main/README.md
- README SHA: 6980a6b4f3495829a31fd78e4fb2a8a5146660b6
- Manifests: package.json, main/integration-tests/package.json, main/packages/assembly/package.json, main/packages/main-commands/package.json, main/packages/main-controllers/package.json, main/packages/main-services/package.json
- Sampled source files: components/appstream-image-builder/packages/assembly/lib/index.js, components/appstream-image-builder/packages/post-deployment-steps/lib/index.js, components/appstream-image-builder/packages/workflow-steps/lib/index.js, components/base-auth-cognito/packages/assembly/lib/index.js
- Git tree state: captured
- Evidence fingerprint: 6c06fc356139108fec18c4646048e8db74056823e176378c11600dd5354eb3dc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
