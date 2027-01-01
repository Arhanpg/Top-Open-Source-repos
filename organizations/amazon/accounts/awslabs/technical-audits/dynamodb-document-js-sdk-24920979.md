# awslabs/dynamodb-document-js-sdk

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/dynamodb-document-js-sdk
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:35:36+00:00

## Project purpose

**NOTE:** As of September 10, 2015, this version of the Document SDK will be deprecated in favor of the [AWS.DynamoDB.DocumentClient][1] in the [official AWS SDK for JavaScript][2]. This repository will continued to be hosted, but not maintained outside of bug reports. In addition, discussion and request for guidance should be directed at the [official AWS SDK for JavaScript][2]. Here's how you can get started with [the new client!][3]

## Why this project is used

DynamoDB Document SDK in Javascript

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HTML, JavaScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk, chai, mocha, uglify-js
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/condition.js, lib/datatypes.js, lib/dynamodb-doc.js, lib/formatter.js

## Setup and usage

- Basic Usage:: // Basic Scalar Datatypes
- Basic Usage:: params.TableName = "Users";
- Basic Usage:: params.Item = {UserId : "John",
- Basic Usage:: Pic : docClient.StrToBin("someURI")};
- Basic Usage:: docClient.putItem(params, pfunc);
- Basic Usage:: params.TableName = "Users";
- Basic Usage:: params.Key = {UserId : "John"};
- Basic Usage:: docClient.getItem(params, pfunc);

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/dynamodb-document-js-sdk/blob/master/README.md
- README SHA: 762ee34f386610a8290883849de36decda825a8f
- Manifests: package.json
- Sampled source files: lib/condition.js, lib/datatypes.js, lib/dynamodb-doc.js, lib/formatter.js
- Git tree state: captured
- Evidence fingerprint: 6f290e7f2294280002c170cce22ab905ea6a2a923f0e1dd6c9d944a8399cab3c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
