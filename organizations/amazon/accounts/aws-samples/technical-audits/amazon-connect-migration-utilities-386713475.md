# aws-samples/amazon-connect-migration-utilities

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-migration-utilities
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:27:48+00:00

## Project purpose

Amazon Connect is an omnichannel cloud contact center that helps companies provide superior customer service at a lower cost. Amazon Connect provides a seamless experience across voice and chat for customers and agents. This includes one set of tools for skills-based routing, powerful real-time and historical analytics, and easy-to-use intuitive management tools – all with pay-as-you-go pricing.

## Why this project is used

Amazon Connect is an omnichannel cloud contact center that helps companies provide superior customer service at a lower cost. Amazon Connect provides a seamless experience across voice and chat for customers and agents. This includes one set of tools for skills-based routing, powerful real-time and historical analytics, and easy-to-use intuitive management tools – all with pay-as-you-go pricing.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, cfn-response-async, pydash
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: custom-resources/create-connect-lambda-permission/index.js, custom-resources/create-connect-lex-permission/index.js, create-contact-flow-template.py, create-source-manifest-file.py

## Setup and usage

- Usage: There are two Python scripts included in the project:
- Usage: - create-source-manifest-file.py - creates a file containing names and ids of resources in the **source** instance of Connect such as defaut queues, audio prompts, and routing profiles along with any existing contact flows in the source account.
- Usage: The resulting source-manifest.json file is used to map ids between the destination account and the source account.
- Usage: - create-contact-flow-template.py- creates an AWS CloudFormation template that you can use to import contact flows to a destination Connect instance.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-migration-utilities/blob/main/README.md
- README SHA: a470700d51754bf7334639312e61139a3cb1f0e6
- Manifests: requirements.txt, custom-resources/create-connect-lambda-permission/package.json, custom-resources/create-connect-lex-permission/package.json
- Sampled source files: custom-resources/create-connect-lambda-permission/index.js, custom-resources/create-connect-lex-permission/index.js, create-contact-flow-template.py, create-source-manifest-file.py
- Git tree state: captured
- Evidence fingerprint: a8307245879fa30bbd8895c154c8d14e3b568e0d9ae907985efa9221ef367ba4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
