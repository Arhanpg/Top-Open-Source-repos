# awslabs/aws-automated-incident-response-and-forensics

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-automated-incident-response-and-forensics
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:32:47+00:00

## Project purpose

This use-case was developed for a customer in the automotive industry operating a large set of accounts. Their problems were:

## Why this project is used

This use-case was developed for a customer in the automotive industry operating a large set of accounts. Their problems were:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: Note that this framework does not intend to generate artifacts which can be considered as electronic evidence, submissible in court.
- SecurityHub Actions: If you want to create a custom action so that you can use the dropdown box from Security Hub, you can deploy the CFN template found under “modules/Security Hub Custom Actions“. Subsequently you will need to modify the ”IRAutomation“ role in each of the member accounts to allow the Lambda function that executes the action to assume the ”IRAutomation
- SecurityHub Actions: To do this, go to each member account, find the “IRAutiomation” IAM role:
- SecurityHub Actions: [Image: image.png]And subsequently add “arn:aws:iam::9999999:role/SecurityHubCustomActionLambdaRole” (replace 9999999 with your security account id) so that the policy looks like this:
- SecurityHub Actions: "Version":"2012-10-17",
- SecurityHub Actions: "arn:aws:iam::9999999:role/MemoryAutomationLambdaRole",
- SecurityHub Actions: "arn:aws:iam::9999999:role/SnapshotAutomationLambdaRole",
- SecurityHub Actions: "arn:aws:iam::9999999:role/SecurityHubCustomActionLambdaRole"

## Evidence and provenance

- README: https://github.com/awslabs/aws-automated-incident-response-and-forensics/blob/main/README.md
- README SHA: 683c7a223aa52266b58b19c0ef062dd31e1afbf7
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 56dbbd1928bcbae694c55bf2fbe8fb8a920922abdd57c8c50fe73899577c4201

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
