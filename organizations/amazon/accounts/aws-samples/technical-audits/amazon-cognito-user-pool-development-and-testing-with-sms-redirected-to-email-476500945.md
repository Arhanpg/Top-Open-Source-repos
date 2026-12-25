# aws-samples/amazon-cognito-user-pool-development-and-testing-with-sms-redirected-to-email

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cognito-user-pool-development-and-testing-with-sms-redirected-to-email
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:37:05+00:00

## Project purpose

You can use a Custom SMS sender Lambda trigger to evaluate the SMS capabilities of Amazon Cognito user pool. You can set up a test environment that, instead of sending SMS messages, sends messages to an email address that you choose.

## Why this project is used

You can use a Custom SMS sender Lambda trigger to evaluate the SMS capabilities of Amazon Cognito user pool. You can set up a test environment that, instead of sending SMS messages, sends messages to an email address that you choose.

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

- Notes and security considerations: 1. Don’t use this solution in a production environment.
- Notes and security considerations: 2. The codes that this solution generates are private and can be used to gain access to your app. All SMS messages are
- Notes and security considerations: sent to a single email address. Secure access to your SNS topic accordingly.
- Notes and security considerations: 3. You create all of the resources that this solution uses, including the CloudWatch log groups, in one stack. Make a
- Notes and security considerations: copy of any Lambda function logs that you want to preserve before you delete a stack from this template.
- Notes and security considerations: 4. When your CloudFormation stack creates custom resources, the helper function activates and adds the AWS Encryption
- Notes and security considerations: SDK to the custom SMS sender function as a Lambda layer. When you delete the stack, you also remove the AWS
- Notes and security considerations: Encryption SDK layer. You can’t edit your custom SMS sender Lambda function from the Amazon Cognito console.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cognito-user-pool-development-and-testing-with-sms-redirected-to-email/blob/main/README.md
- README SHA: 47795b7e39b91eb42d273033b847ab9de7a9cb16
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 39ddd2ba50d3d2eedefe2d6d6675e9499d9fbbef9d3895e0465546b60ba4982c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
