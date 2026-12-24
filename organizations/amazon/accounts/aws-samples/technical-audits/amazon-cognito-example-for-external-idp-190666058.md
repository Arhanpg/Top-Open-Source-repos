# aws-samples/amazon-cognito-example-for-external-idp

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cognito-example-for-external-idp
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:29:24+00:00

## Project purpose

This example can be used as a starting point for using Amazon Cognito together with an external IdP (e.g. a SAML 2.0/OIDC provider or a social login provider). It shows how to use triggers in order to map IdP attributes (e.g. LDAP group membership passed on the SAML response as an attribute) to Amazon Cognito User Pools Groups and optionally also to IAM roles.

## Why this project is used

An example for using Amazon Cognito together with an external IdP

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, HTML, JavaScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/ui-react, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb, @babel/plugin-proposal-private-property-in-object, @types/aws-lambda, @types/aws-serverless-express, @types/chai, @types/cors, @types/express-serve-static-core, @types/jest, @types/mocha, @types/node, @types/react, @types/react-dom, @types/sinon, @types/uuid, aws-amplify, aws-cdk, aws-cdk-lib, aws-sdk, aws-serverless-express, chai, copy-node-modules, cors, dynamodb-local, express, fork-ts-checker-webpack-plugin, mocha, nyc, react, react-dom, react-scripts, sinon, source-map-support, ts-node, tslint, typescript, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/api/src/app.ts, lambda/api/src/index.ts, lambda/pretokengeneration/src/index.ts, cdk/src/cdk.ts

## Setup and usage

- Installation: 1. Clone or fork this repo (e.g. git clone git@github.com:aws-samples/amazon-cognito-example-for-external-idp.git)
- Installation: 2. Copy env.sh.template to env.sh (not recommended to be pushed to your git repo, it's in .gitignore as a protection)
- Installation: 3. Edit env.sh and set the values there based on your environment
- Installation: 4. Run ./install.sh which does the following:
- Installation: - Installs all node dependencies (it runs npm install in all relevant sub-folders)
- Installation: - Builds the project (runs tsc -b in each relevant sub-folder - tsc is the TypeScript compiler)
- Installation: - Runs cdk bootstrap - which creates a stack named CDKToolkit (if it was not created already) that helps simplify managing assets.
- Installation: For more information about assets see here

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cognito-example-for-external-idp/blob/master/README.md
- README SHA: 54577e8f4d6fc7eec1ccfcd487f6871f68df381d
- Manifests: cdk/package.json, ui-react/package.json, lambda/api/package.json, lambda/pretokengeneration/package.json
- Sampled source files: lambda/api/src/app.ts, lambda/api/src/index.ts, lambda/pretokengeneration/src/index.ts, cdk/src/cdk.ts
- Git tree state: captured
- Evidence fingerprint: d393bc16201fe6faa9f3094d9a20bd468022f17905deffa9d7616b1219b5ddd1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
