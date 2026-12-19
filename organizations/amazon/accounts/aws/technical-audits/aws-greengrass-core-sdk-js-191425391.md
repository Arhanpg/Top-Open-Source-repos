# aws/aws-greengrass-core-sdk-js

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-greengrass-core-sdk-js
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:12:29+00:00

## Project purpose

The **AWS Greengrass Core SDK for JavaScript** allows developers to write JavaScript Lambda functions which will run within Greengrass.

## Why this project is used

Greengrass Nodejs SDK

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: cbor
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-greengrass-core-sdk/index.js, aws-greengrass-core-sdk/stream-manager/index.js, greengrassExamples/HelloWorld/index.js, greengrassExamples/ShadowOperations/index.js

## Setup and usage

- Getting Started - Hello World: * Copy greengrassExamples/HelloWorld folder to your workspace.
- Getting Started - Hello World: * Create a folder node_modules under HelloWorld folder.
- Getting Started - Hello World: * Unzip aws-greengrass-core-sdk-js.zip into the folder. It should create a folder HelloWorld/node_modules/aws-greengrass-core-sdk
- Getting Started - Hello World: * Use NPM to install the required dependency, cbor. npm i cbor@5.0.1.
- Getting Started - Hello World: * Zip up the content of HelloWorld folder so that the index.js is on the top of the zip file structure.
- Getting Started - Hello World: * Go to AWS Lambda Console.
- Getting Started - Hello World: * Create a new function.
- Getting Started - Hello World: * Choose the Runtime as Node.js 12.x

## Limitations and caveats

- Compatibility¶: As new features are added to AWS IoT Greengrass, newer versions of the AWS IoT Greengrass SDK may be incompatible with older versions of the AWS IoT Greengrass core. The following table lists the compatible SDKs for all GGC releases.
- Compatibility¶: Compatible SDK Versions
- Compatibility: StreamManager has adds a new dependency to this package, cbor==5.0.1.
- Compatibility: Please make sure to include it in your lambda or else the SDK will not function.
- Compatibility: In addition to the new dependency, the 1.6.0 version of this SDK now requires NodeJS version 12
- Compatibility: or greater since NodeJS 6 and 8 are end-of-life. See https://docs.aws.amazon.com/lambda/latest/dg/runtime-support-policy.html.

## Evidence and provenance

- README: https://github.com/aws/aws-greengrass-core-sdk-js/blob/master/readme.md
- README SHA: fecc551ebbfc90074f594326bd04ddf63e487133
- Manifests: aws-greengrass-core-sdk/package.json
- Sampled source files: aws-greengrass-core-sdk/index.js, aws-greengrass-core-sdk/stream-manager/index.js, greengrassExamples/HelloWorld/index.js, greengrassExamples/ShadowOperations/index.js
- Git tree state: captured
- Evidence fingerprint: a410cc1d556648b85c83ac689fee8a6b5a08511086f43f91adee0782814c1430

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
