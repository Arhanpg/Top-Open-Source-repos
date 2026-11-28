# cdklabs/cdk-aws-iot-thing-certificate-policy

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-aws-iot-thing-certificate-policy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:01:45+00:00

## Project purpose

---

## Why this project is used

---

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/integ-runner, @aws-cdk/integ-tests-alpha, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, aws-lambda-context, awslint, boto3, botocore, cdk-nag, cdklabs-projen-project-types, cffi, commit-and-tag-version, constructs, cryptography, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, handlebars, jest, jest-junit, jmespath, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, prettier, projen, pycparser, python-dateutil, s3transfer, six, ts-jest, ts-node, typescript, urllib3
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/handler.ts, src/iot-thing-certificate-policy.ts, src/provider.ts

## Setup and usage

- Usage: import * as cdk from "aws-cdk-lib";
- Usage: import { IotThingCertificatePolicy } from "@cdklabs/cdk-aws-iot-thing-certificate-policy";
- Usage: * A minimum IoT Policy template using substitution variables for actual
- Usage: * policy to be deployed for "region", "account", and "thingname". Allows
- Usage: * the thing to publish and subscribe on any topics under "thing/*" topic
- Usage: * namespace. Normal IoT Policy conventions such as "*", apply.
- Usage: const minimalIotPolicy = {
- Usage: "Version": "2012-10-17",

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-aws-iot-thing-certificate-policy/blob/main/README.md
- README SHA: 4129692898381d8c735fa24f1e894a421179a4aa
- Manifests: package.json, src/thing_cert_policy/requirements.txt
- Sampled source files: src/index.ts, src/handler.ts, src/iot-thing-certificate-policy.ts, src/provider.ts
- Git tree state: captured
- Evidence fingerprint: ea3796b5c5e082ee5797de55908bc6af16a0cc0569adf34fac00d0c31b9b6c92

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
