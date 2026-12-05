# amazon-archives/aws-mobile-ionic-sample

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-mobile-ionic-sample
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:19:10+00:00

## Project purpose

Bootstrap an application built with Ionic v2 on AWS. Ionic is a JavaScript framework that uses Angular and Apache Cordova to run natively on mobile devices. The app will allow users to create, view, update, and delete project tasks. Users will also be able to sign-up and login to gain access to authorized AWS resources. The app will also provide guests access that will allow users which haven't logged-in to view a summary in a task dashboard.

## Why this project is used

It is a Ionic Sample App that displays how web developers can integrate their front end with AWS on the backend. The App interacts with AWS Cognito, API Gateway, Lambda and DynamoDB on the backend.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, HTML, JavaScript, CSS, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/http, @angular/platform-browser, @angular/platform-browser-dynamic, @ionic-native/core, @ionic-native/splash-screen, @ionic-native/status-bar, @ionic/app-scripts, @ionic/cli-plugin-ionic-angular, @ionic/storage, @types/aws4, @types/crypto-js, @types/node, amazon-cognito-identity-js, async, aws-sdk, aws4, chance, crypto-js, immutable, ionic, ionic-angular, ionicons, lodash, lodash.groupby, lodash.keyby, lodash.map, lodash.orderby, lodash.values, moment, ng2-charts, querystring-browser, rxjs, sw-toolbox, typescript, uuid, zone.js
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: backend/lambda/index.js, bootstrap/index.js, client/src/app/app.component.ts, client/src/app/app.config.ts

## Setup and usage

- Getting started: First clone this repo: git clone https://github.com/awslabs/aws-mobile-ionic-sample
- Advanced Usage: Using the Sign-up, Login and Sigv4Http services in your application: The services implemented in this demo app can easily be added to any Ionic project to make signed requests towards API Gateway, and to handle user sign-up and login. The sections below highlight how to do so.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-mobile-ionic-sample/blob/master/README.md
- README SHA: 36f0335c84230e5ba028c25a1836a93996fe1b8c
- Manifests: bootstrap/package.json, client/package.json
- Sampled source files: backend/lambda/index.js, bootstrap/index.js, client/src/app/app.component.ts, client/src/app/app.config.ts
- Git tree state: captured
- Evidence fingerprint: 8a80c4a169b71ad2ebbd57432c8edc5a8e26c610bc5eca6478e21fd36e83bb56

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
