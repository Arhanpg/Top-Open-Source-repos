# aws/aws-greengrass-core-sdk-java

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-greengrass-core-sdk-java
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:10:29+00:00

## Project purpose

The **AWS Greengrass Core SDK for Java** enables Java developers to develop Lambda functions which will run within Greengrass.

## Why this project is used

Greengrass Java SDK

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Getting Started - Hello World: * Copy samples/HelloWorld folder to your workspace.
- Getting Started - Hello World: * Create libs folder within HelloWorld folder and copy GreengrassJavaSDK.jar/GreengrassJavaSDK-Slim.jar file from sdk/slim-sdk folder into
- Getting Started - Hello World: * You should see a HelloWorld.zip in build/distributions folder.
- Getting Started - Hello World: * Go to AWS Lambda Console.
- Getting Started - Hello World: * Create a new function.
- Getting Started - Hello World: * Choose the Runtime as Java 8.
- Getting Started - Hello World: * Upload HelloWorld.zip file in _Lambda function code_ section.
- Getting Started - Hello World: * Handler is com.amazonaws.greengrass.examples.HelloWorld::handleRequest. The format of handler for java functions is package.class::method-reference.

## Limitations and caveats

- Compatibility: As new features are added to AWS IoT Greengrass, newer versions of the AWS IoT Greengrass SDK may be incompatible with older versions of the AWS IoT Greengrass core. The following table lists the compatible SDKs for all GGC releases.
- Compatibility: | GGC Version | Compatible SDK Versions |
- Compatibility: | ------------- | ------------- |
- Compatibility: | 1.0.x-1.6.x | 1.0.x |
- Compatibility: | 1.7.x-1.9.x | 1.0.x-1.3.x |
- Compatibility: | 1.10.x | 1.0.x-1.4.x |
- Compatibility: | 1.11.x | 1.0.x-1.5.x |

## Evidence and provenance

- README: https://github.com/aws/aws-greengrass-core-sdk-java/blob/master/readme.md
- README SHA: 099e3556a1a6c9b2f36f190e85a81dc62a230c93
- Manifests: samples/BinaryLambdaInvoke/build.gradle, samples/HelloWorld/build.gradle, samples/LambdaInvoke/build.gradle, samples/ShadowOperation/build.gradle, samples/StreamManagerKinesis/build.gradle, samples/StreamManagerS3/build.gradle
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 1e245bff079738fbebf3650d8b2567dd9a6b434b5686149aac22a79cfc6d6d85

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
