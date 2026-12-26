# aws-samples/amazon-connect-with-bankid-integration

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-with-bankid-integration
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:56:19+00:00

## Project purpose

Securely identifying customers during an inbound call can be a legal requirement for many contact centers, especially in the financial industry. BankID is by far the largest electronic identification system in Sweden, with a current usage rate of 94% among smartphone users. With BankID, you get a stable and secure solution that the vast majority of your customers already use and trust. With Amazon Connect, you can build high-quality omnichannel voice and interactive chat experiences to support your customers from anywhere.

## Why this project is used

This code will set up a contact flow/IVR for real time authentication with Mobile BankID and can be deployed in minutes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Jinja2, MarkupSafe, certifi, cfnresponse, charset-normalizer, idna, pybankid, requests, six, urllib3
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: code/bankid-auth/lambda_function.py, code/deploy-contact-flow/lambda_function.py, get-latest-bankid-test-certificates.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-with-bankid-integration/blob/main/README.md
- README SHA: 48e59877aec41f6728d0dd96e4eb586430ee1a08
- Manifests: code/bankid-auth/requirements.txt, code/deploy-contact-flow/requirements.txt
- Sampled source files: code/bankid-auth/lambda_function.py, code/deploy-contact-flow/lambda_function.py, get-latest-bankid-test-certificates.sh
- Git tree state: captured
- Evidence fingerprint: 9d82794e528d2069fbfa16d99fdb9bd29005d4390b75a7a42b768edaf993a19a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
