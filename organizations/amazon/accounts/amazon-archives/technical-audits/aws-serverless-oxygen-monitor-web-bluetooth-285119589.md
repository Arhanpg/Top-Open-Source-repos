# amazon-archives/aws-serverless-oxygen-monitor-web-bluetooth

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-serverless-oxygen-monitor-web-bluetooth
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:52:55+00:00

## Project purpose

This is an example application for interacting with bluetooth pulse oximeters using an AWS Amplify web front-end and AWS Serverless backend. The Amplify front-end uses web bluetooth to interact with the device and make calls to the backend to store a user's oxygen levels and pulse rate in an Amazon DynamoDB table.

## Why this project is used

This is an example application for interacting with bluetooth pulse oximeters using an AWS Amplify web front-end and AWS Serverless backend. The Amplify front-end uses web bluetooth to interact with the device and make calls to the backend to store a user's oxygen levels and pulse rate in an Amazon DynamoDB table.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Vue, Python, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @vue/cli-plugin-babel, @vue/cli-plugin-eslint, @vue/cli-service, aws-amplify, aws-amplify-vue, aws-sdk, babel-eslint, core-js, eslint, eslint-plugin-vue, popper.js, uuid, vue, vue-awesome, vue-js-modal, vue-template-compiler, vue-trend-chart
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: serverless-backend/lambda_functions/addLevels/app.py, serverless-backend/lambda_functions/fetchLevels/app.py, serverless-backend/lambda_functions/fetchSharedUserLevels/app.py, serverless-backend/lambda_functions/fetchUsersWithAccess/app.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-serverless-oxygen-monitor-web-bluetooth/blob/master/README.md
- README SHA: e99043ecd434059cab484171ef5e162b5ac95bd1
- Manifests: amplify-frontend/package.json
- Sampled source files: serverless-backend/lambda_functions/addLevels/app.py, serverless-backend/lambda_functions/fetchLevels/app.py, serverless-backend/lambda_functions/fetchSharedUserLevels/app.py, serverless-backend/lambda_functions/fetchUsersWithAccess/app.py
- Git tree state: captured
- Evidence fingerprint: 88f92f3afaa091ec78e661f427a36599f0a944aebbcac2b082bec98fa9d86ffd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
