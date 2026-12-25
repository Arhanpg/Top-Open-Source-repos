# aws-samples/amazon-connect-alexa-skill-integration

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-alexa-skill-integration
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:37:01+00:00

## Project purpose

1. Clone code repository 2. Sign into your Amazon Connect instance. 3. Navigate to the “Routing” tab, select “Contact flows” and click on “Create contact flow”. 4. Click on the drop-down menu (arrow) next to “Save” and select “Import flow (beta)”. 5. Click on “Select” and choose the /ConnectContactFlows/CreateCallBackFlow file downloaded from step 1. 6. Click on “Save” and “Publish”. 7. Repeat steps 3 through 6 for /ConnectContactFlows/ChatCustomerQueue. 8. Update Alexa Parameters under /scripts/upload-credentials.sh

## Why this project is used

1. Clone code repository 2. Sign into your Amazon Connect instance. 3. Navigate to the “Routing” tab, select “Contact flows” and click on “Create contact flow”. 4. Click on the drop-down menu (arrow) next to “Save” and select “Import flow (beta)”. 5. Click on “Select” and choose the /ConnectContactFlows/CreateCallBackFlow file downloaded from step 1. 6. Click on “Save” and “Publish”. 7. Repeat steps 3 through 6 for /ConnectContactFlows/ChatCustomerQueue. 8. Update Alexa Parameters under /scripts/upload-credentials.sh

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-lambda-python, @aws-cdk/aws-ssm, @aws-cdk/core, @types/jest, @types/node, ask-cli, ask-sdk-core, ask-sdk-model, aws-cdk, aws-sdk, cdk-alexa-skill, jest, module-alias, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lambda/skill-backend/index.js, lib/alexa-cdk-stack.ts, bin/alexa-cdk.ts, jest.config.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-alexa-skill-integration/blob/main/README.md
- README SHA: e795911a72e58276615752f33eda92987a3db182
- Manifests: package.json, src/lambda/skill-backend/package.json, src/layers/ask-sdk-core/nodejs/package.json, src/layers/aws-sdk/nodejs/package.json
- Sampled source files: src/lambda/skill-backend/index.js, lib/alexa-cdk-stack.ts, bin/alexa-cdk.ts, jest.config.js
- Git tree state: captured
- Evidence fingerprint: 406a0caeba07c6aecd3639ece87899bb244c3c9de72cd1f176000c187d12f272

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
