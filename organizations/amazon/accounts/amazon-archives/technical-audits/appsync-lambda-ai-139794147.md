# amazon-archives/appsync-lambda-ai

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/appsync-lambda-ai
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T20:59:37+00:00

## Project purpose

This app demonstrates how you can use a Lambda function as an AWS AppSync datasource to perform really cool operations and return the result in a GraphQL query. In this example, we build an app that allows someone to put the text they would like to translate into the app, the app then returns the translation into voice for the user to play back.

## Why this project is used

Demo of using a GraphQL resolver to hit a lambda function, interact with Amazon Translate & Amazon Polly, return the response & play it back in the app.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Objective-C, Starlark, Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-amplify, aws-sdk, babel-preset-react-native, buffer, jest, react, react-native, react-native-elements, react-native-sound, react-native-vector-icons, react-test-renderer, util, uuid
- Build/package tools: Gradle build file, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: App.js, index.js, lambda/index.js, android/app/src/main/java/com/rntranslate/MainActivity.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/appsync-lambda-ai/blob/master/README.md
- README SHA: dd804ddd34a76773c71ea9f36b5b228291e1f542
- Manifests: package.json, android/build.gradle, lambda/package.json, android/app/build.gradle
- Sampled source files: App.js, index.js, lambda/index.js, android/app/src/main/java/com/rntranslate/MainActivity.java
- Git tree state: captured
- Evidence fingerprint: b8783e2ae781d233cce0ab282dea846564e8abc39d40ce5eae8fb84b9a5708f1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
