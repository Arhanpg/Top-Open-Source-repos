# awslabs/aws-greengrass-labs-certificate-rotator

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-certificate-rotator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:15:08+00:00

## Project purpose

Device certificate and private key rotation is a security best practice defined in the IoT Lens for the AWS Well-Architected Framework. At the time of writing however, AWS IoT does not offer a device certificate rotation service or feature. It's left to application builders to implement both the device software and the cloud backend to achieve device certificate rotation.

## Why this project is used

Greengrass component and companion cloud backend for rotating the core device certificate and private key

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, RobotFramework, JavaScript, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @swc/core, @swc/jest, @types/jest, @types/node, PyYAML, asn1crypto, aws-cdk, aws-cdk-lib, awsiotsdk, bandit, boto3, cdk-nag, constructs, cryptography, jest, mypy, pylint, pytest, pytest-cov, pytest-mock, python-pkcs11, robotframework, tsx, types-PyYAML, typescript, wheel
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: artifacts/main.py, backend/lib/certificate-rotator-stack.ts, cicd/lib/cicd-stack.ts, artifacts/config.py

## Setup and usage

- Getting Started: Please ensure that all Requirements and Prerequisites have been met before deploying the component or the cloud backend.

## Limitations and caveats

- Platform: This component supports all platforms and architectures supported by Greengrass itself.
- Hardware Security Module: If the Greengrass core device uses a Hardware Security Module (HSM), it must support the following PKCS#11 API operations in addition to the PKCS#11 API operations required by Greengrass:
- Security Scanning: Security scanning is performed using Bandit. Example execution:
- Security Scanning: bandit -r -v artifacts backend/lambda libs *.py

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-certificate-rotator/blob/main/README.md
- README SHA: 72ef8a312e32cb679250246a5242c771750ffb82
- Manifests: requirements.txt, artifacts/requirements.txt, backend/package.json, cicd/package.json, robot/requirements.txt
- Sampled source files: artifacts/main.py, backend/lib/certificate-rotator-stack.ts, cicd/lib/cicd-stack.ts, artifacts/config.py
- Git tree state: captured
- Evidence fingerprint: b4c807719cfd25fa56cef1e275e4ad5755ac0f8942a6e793be516441192a6bad

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
