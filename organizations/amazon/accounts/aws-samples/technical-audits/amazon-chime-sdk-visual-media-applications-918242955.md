# aws-samples/amazon-chime-sdk-visual-media-applications

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-chime-sdk-visual-media-applications
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:44:47+00:00

## Project purpose

This solution demonstrates how combining AWS Step Functions and Amazon Chime SDK PSTN audio service streamlines the development of reliable telephony applications through visual workflow design and managed error handling. We provided a sample telephony application implementing six core business phone features, showcasing how the solution effectively manages multiple conditional paths and edge cases like disconnections and invalid inputs. The serverless architecture created enables seamless integration between the two services through JSON-based communication, while providing automatic scaling and pay-per-use pricing. Together, these components create a robust foundation for building sophisticated telephony applications that reduce maintenance costs and enhance reliability.

## Why this project is used

This solution demonstrates how combining AWS Step Functions and Amazon Chime SDK PSTN audio service streamlines the development of reliable telephony applications through visual workflow design and managed error handling. We provided a sample telephony application implementing six core business phone features, showcasing how the solution effectively manages multiple conditional paths and edge cases like disconnections and invalid inputs. The serverless architecture created enables seamless integration between the two services through JSON-based communication, while providing automatic scaling and pay-per-use pricing. Together, these components create a robust foundation for building sophisticated telephony applications that reduce maintenance costs and enhance reliability.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-amazon-chime-resources, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/media-app-blog1-stack.ts, src/lambda_place_chime_outbound_call/lambda_function.py, src/lambda_process_pstn_audio_service_calls/lambda_function.py, bin/media-app-blog1.ts

## Setup and usage

- Getting Started: 1. **Clone the repository**
- Getting Started: git clone https://github.com/aws-samples/amazon-chime-sdk-visual-media-applications
- Getting Started: cd amazon-chime-sdk-visual-media-applications
- Getting Started: 2. **Bootstrap the stack**

## Limitations and caveats

- Security: - Lambda functions run with least-privilege permissions
- Security: - All resources use AWS IAM for access control
- Security: - Communication between services occurs through secure AWS channels

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-chime-sdk-visual-media-applications/blob/main/README.md
- README SHA: 8ae550cad83d560de4162cf3038714cc23595e8b
- Manifests: package.json
- Sampled source files: lib/media-app-blog1-stack.ts, src/lambda_place_chime_outbound_call/lambda_function.py, src/lambda_process_pstn_audio_service_calls/lambda_function.py, bin/media-app-blog1.ts
- Git tree state: captured
- Evidence fingerprint: c51f4b332dfec7c3da770e3e581775fe51ea07e9e5d354097c2d9eaf278ab9e9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
