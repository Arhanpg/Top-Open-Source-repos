# aws-samples/amazon-eventbridge-producer-consumer-example

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eventbridge-producer-consumer-example
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:03:11+00:00

## Project purpose

This example application creates two AWS Lambda functions - a producer and a consumer. The SAM template deploys these functions, together with an EventBridge rule that determines which events are routed to the consumer.

## Why this project is used

A simple producer/consumer example for Amazon EventBridge. Questions? @jbesw.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: atmConsumer/handler.js, atmProducer/events.js, atmProducer/handler.js, atmProducer/localTest.js

## Setup and usage

- Installation Instructions: 1. Create an AWS account if you do not already have one and login.
- Installation Instructions: 1. Install Git and install the AWS Serverless Application Model CLI on your local machine.
- Installation Instructions: 1. Create a new directory, navigate to that directory in a terminal and enter https://github.com/aws-samples/amazon-eventbridge-producer-consumer-example.
- Installation Instructions: 1. From the command line, run:
- Installation Instructions: cd ./amazon-eventbridge-producer-consumer-example
- Installation Instructions: Choose a stack name, select the desired AWS Region, and allow SAM to create roles with the required permissions. Once you have run guided mode once, you can use sam deploy in future to use these defaults.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eventbridge-producer-consumer-example/blob/master/README.md
- README SHA: 560d3d4226aeddf60039695502348c46ee6e59e6
- Manifests: atmProducer/package.json
- Sampled source files: atmConsumer/handler.js, atmProducer/events.js, atmProducer/handler.js, atmProducer/localTest.js
- Git tree state: captured
- Evidence fingerprint: 1f3e8de841b8512a7ae33c627840b0471d36212ddbafabe995cf2806d45bb0e7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
