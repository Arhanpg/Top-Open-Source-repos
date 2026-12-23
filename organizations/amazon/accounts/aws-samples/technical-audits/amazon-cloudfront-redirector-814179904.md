# aws-samples/amazon-cloudfront-redirector

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudfront-redirector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:19:32+00:00

## Project purpose

HTTP URL redirection is a widely used mechanism on web servers to redirect users to a different location than the one originally requested. This mechanism fulfills a variety of use cases, such as supporting legacy URLs, links, and bookmarks that have been discontinued due to business or infrastructure changes, or serving users from an alternative location that offers tailored content and improved performance.

## Why this project is used

HTTP URL redirection is a widely used mechanism on web servers to redirect users to a different location than the one originally requested. This mechanism fulfills a variety of use cases, such as supporting legacy URLs, links, and bookmarks that have been discontinued due to business or infrastructure changes, or serving users from an alternative location that offers tailored content and improved performance.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Python, TypeScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-lambda-python-alpha, @aws-sdk/client-cloudfront-keyvaluestore, @aws-sdk/signature-v4-crt, @aws-sdk/signature-v4-multi-region, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, langchain, pandas, papaparse, source-map-support, ts-jest, ts-node, typescript, urllib3
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cloudfront-functions/viewer-request/index.js, src/lambda-functions/apache-importer/main.py, lib/amazon-cloudfront-redirector-kvstore-stack.ts, src/lambda-functions/apache-importer/example_rules_v3.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudfront-redirector/blob/main/README.md
- README SHA: 1852d03b34653e51e1d22ad0b293bd9b1ce6b547
- Manifests: package.json, src/lambda-functions/llm-layer/requirements.txt, src/lambda-functions/redirect-importer/package.json, src/lambda-functions/kvs-layer/nodejs/kvs_utils/package.json, src/lambda-functions/s3-layer/nodejs/s3_utils/package.json
- Sampled source files: src/cloudfront-functions/viewer-request/index.js, src/lambda-functions/apache-importer/main.py, lib/amazon-cloudfront-redirector-kvstore-stack.ts, src/lambda-functions/apache-importer/example_rules_v3.py
- Git tree state: captured
- Evidence fingerprint: 15e61c941467f119b2227e6e3c71b6926788be308df3ef4de0de21361b3a6642

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
