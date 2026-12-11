# amazon-archives/awsmobile-cli

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/awsmobile-cli
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:13:48+00:00

## Project purpose

> **Important**: The following content applies if you are already using the AWS Mobile CLI to configure your backend. If you are building a new mobile or web app, or you're adding cloud capabilities to your existing app, use the new AWS Amplify CLI instead. With the new Amplify CLI, you can use all of the features described in Announcing the AWS Amplify CLI toolchain, including AWS CloudFormation functionality that provides additional workflows.

## Why this project is used

CLI experience for Frontend developers in the JavaScript ecosystem.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-cognito-identity-js, archiver, aws-amplify, aws-sdk, aws-serverless-express, body-parser, chalk, codecov, commander, deep-equal, download-git-repo, express, extract-zip, fs-extra, graphql, http, https, inquirer, jest, js-yaml, mime-types, mockirer, moment, n-readlines, opn, ora, os, path, util, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __tests__/lib/aws-operations/aws-client.test.js, __tests__/lib/aws-operations/aws-config-info-manager.test.js, __tests__/lib/aws-operations/aws-config-manager.test.js, __tests__/lib/aws-operations/aws-config-new-user.test.js

## Setup and usage

- Installation: The easiest way to install is using npm or yarn
- Installation: npm install -g awsmobile-cli
- Installation: yarn global add awsmobile-cli
- Getting Started: To create a new Mobile Hub project and pull the project configuration into your app, run the following command on your terminal.
- Getting Started: Running this command enables your Mobile Hub project with two default features: (1) Analytics, for receiving the analytics sent from your app and (2) Hosting and Streaming for easily hosting your app in the cloud. The command also adds the AWS Amplify JavaScript library to your app so you can easily integrate Analytics, as well as other features pr
- Usage: Go to the AWS Mobile Docs to learn more about the usage of the awsmobile-cli and some sample codes to get your app up and running.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/awsmobile-cli/blob/master/README.md
- README SHA: 9c78b0afacd2f82bdb9248c81e111f7b3b323fe8
- Manifests: package.json, lib/feature-operations/backend-templates/cloud-api/dynamo-api/files/package.json, lib/feature-operations/backend-templates/cloud-api/lambda-package/files/package.json
- Sampled source files: __tests__/lib/aws-operations/aws-client.test.js, __tests__/lib/aws-operations/aws-config-info-manager.test.js, __tests__/lib/aws-operations/aws-config-manager.test.js, __tests__/lib/aws-operations/aws-config-new-user.test.js
- Git tree state: captured
- Evidence fingerprint: d14d7cbcec7e9bfc855c4a112670c75442b143a820900e212a10a2d78f4bfdc6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
