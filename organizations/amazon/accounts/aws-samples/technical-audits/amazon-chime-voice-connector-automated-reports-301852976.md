# aws-samples/amazon-chime-voice-connector-automated-reports

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-chime-voice-connector-automated-reports
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:01:39+00:00

## Project purpose

Amazon Chime Voice Connector lets you place inexpensive, secure telephone calls to over 100 countries from your on-premises phone system, using your internet connection or AWS Direct Connect. Voice Connector has no upfront fees or long-term commitments, which means you pay only for the voice minutes and phone numbers you use.

## Why this project is used

This sample project enriches Amazon Chime Voice Connector CDR records with the total cost of the phone call and allows you to visualize the daily, weekly and monthly costs through AWS QuickSight.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk-bom, aws-java-sdk-pricing, aws-java-sdk-s3, aws-lambda-java-core, aws-lambda-java-events, commons-io, json, junit, maven-compiler-plugin, maven-shade-plugin, mockito-core, pricefunction
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: price_lookup_function/src/main/java/com/amazonaws/samples/chimevoiceconnector/LambdaFunctionHandler.java

## Setup and usage

- Quick Start: The quick start guide is intended to deploy the sample application in your own AWS account using a cloud formation template.
- Quick Start: 1. Sign-in to AWS or Create an Account
- Quick Start: 2. Create an AWS Bucket. This will be known as the **target** S3 bucket and will be used to store enriched CDR records. Please make sure your bucket is located in us-east-1 region.
- Quick Start: 3. Upload packaged code **‘pricefunction-1.0.0.jar’** provided in project root directory to your target AWS Bucket.
- Quick Start: 4. Using AWS Console, select **‘CloudFormation’** from the list of AWS Services.
- Quick Start: 5. Choose **‘Create Stack’**.
- Quick Start: 6. Select **‘Template is ready’** and **‘Upload a template file’**
- Quick Start: **Note:**. Please make sure that your cloudformation region (i.e. N.Virginia) is in the same region as your source and target S3 buckets.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-chime-voice-connector-automated-reports/blob/main/README.md
- README SHA: 1933a8e619752ad0315be38f176ed89bfc5cf0c8
- Manifests: price_lookup_function/pom.xml
- Sampled source files: price_lookup_function/src/main/java/com/amazonaws/samples/chimevoiceconnector/LambdaFunctionHandler.java
- Git tree state: captured
- Evidence fingerprint: 3418ecdddbae8a21603104d098513716569abe3f411f2a1659169481879fd63a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
