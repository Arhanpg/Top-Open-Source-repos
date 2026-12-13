# amazon-archives/elasticache-geospatial-public-bikes

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/elasticache-geospatial-public-bikes
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:47:34+00:00

## Project purpose

public-bikes is a sample project that utilizes the AWS Serverless Application Model (SAM) in conjunction with Amazon ElastiCache to find nearby public bike stations.

## Why this project is used

Sample application that demonstrates use of Redis Geospatial commands using Amazon ElastiCache, AWS Lambda, and Serverless Application Model.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Objective-C, Python, Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk, babel-jest, babel-preset-react-native, jest, react, react-native, react-native-config, react-native-maps, react-test-renderer, redis
- Build/package tools: Gradle build file, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: server/stream/index.js, app/PublicBikesApp/__tests__/index.android.js, app/PublicBikesApp/__tests__/index.ios.js, app/PublicBikesApp/android/app/src/main/java/com/publicbikesapp/MainActivity.java

## Setup and usage

- Getting Started: To get started, clone this repository locally:
- Getting Started: $ git clone https://github.com/awslabs/elasticache-geospatial-public-bikes.git
- Getting Started: The repository contains CloudFormation templates and source code to deploy and run a complete sample application.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/elasticache-geospatial-public-bikes/blob/master/README.md
- README SHA: 1c64f4c1dc408e6f64b405bf1839df2ee2a3e4a7
- Manifests: app/PublicBikesApp/package.json, server/api/package.json, server/stream/package.json, app/PublicBikesApp/android/build.gradle, app/PublicBikesApp/android/app/build.gradle
- Sampled source files: server/stream/index.js, app/PublicBikesApp/__tests__/index.android.js, app/PublicBikesApp/__tests__/index.ios.js, app/PublicBikesApp/android/app/src/main/java/com/publicbikesapp/MainActivity.java
- Git tree state: captured
- Evidence fingerprint: cd0457e813a913c31c37e1574d8e0c92c49151ad8d76a2033fba4a0ab0a6493f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
