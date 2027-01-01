# aws-samples/amazon-eventbridge-partnerevent-example

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eventbridge-partnerevent-example
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T09:59:34+00:00

## Project purpose

This example application creates an Amazon EventBridge event bus, an associated event rule, and a Lambda function. The SAM template accepts the external partner event source name as a parameter and creates these components. When the partner event source receives an event from a linked MongoDB database trigger, it triggers the rule and invokes a Lambda function that logs the payload into Amazon CloudWatch.

## Why this project is used

This example application creates an Amazon EventBridge event bus, an associated event rule, and a Lambda function. The SAM template accepts the external partner event source name as a parameter and creates these components. When the partner event source receives an event from a linked MongoDB database trigger, it triggers the rule and invokes a Lambda function that logs the payload into Amazon CloudWatch.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: eventLambda/index.js

## Setup and usage

- Installation Instructions: 1. Create an AWS account if you do not already have one and login.
- Installation Instructions: 2. Install Git and install the AWS Serverless Application Model CLI on your local machine.
- Installation Instructions: 3. Create partner event source by linking AWS with EventBridge partner (e.g. using MongoDB Atlas DB Trigger integration with EventBridge).
- Installation Instructions: 4. Create a new directory, navigate to that directory in a terminal and using command line clone the repository: git clone https://github.com/gogitkrish/amazon-eventbridge-partnerevent-example.
- Installation Instructions: 5. From the command line, run:
- Installation Instructions: cd ./amazon-eventbridge-partnerevent-example
- Installation Instructions: Choose a stack name, input the paratner event source name, and allow SAM to create the event bus, rule, and Lambda function.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eventbridge-partnerevent-example/blob/main/README.md
- README SHA: 693013f45ea1de20b788cf15e06fff6d772a8b0a
- Manifests: none
- Sampled source files: eventLambda/index.js
- Git tree state: captured
- Evidence fingerprint: a11d4ef25464dd8be3dfb37908778ccfd2226721e71d4473a1e1cd72b4a2eeba

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
