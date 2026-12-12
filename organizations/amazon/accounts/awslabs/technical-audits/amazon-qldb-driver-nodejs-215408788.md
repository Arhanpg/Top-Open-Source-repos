# awslabs/amazon-qldb-driver-nodejs

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-qldb-driver-nodejs
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:29:53+00:00

## Project purpose

This is the Node.js driver for Amazon Quantum Ledger Database (QLDB), which allows Node.js developers to write software that makes use of Amazon QLDB.

## Why this project is used

A NodeJs implementation of a driver for Amazon QLDB.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-qldb, @aws-sdk/client-qldb-session, @smithy/node-http-handler, @smithy/smithy-client, @types/chai, @types/chai-as-promised, @types/mocha, @types/node, @types/sinon, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, chai, chai-as-promised, cross-env, eslint, eslint-plugin-jsdoc, grunt, ion-hash-js, ion-js, jsbi, mocha, mocha-param, nyc, semaphore-async-await, sinon, ts-node, typedoc, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.ts, src/Communicator.ts, src/errors/Errors.ts, src/integrationtest/SessionManagement.test.ts

## Setup and usage

- Getting Started: Please see the Quickstart guide for the Amazon QLDB Driver for Node.js.
- Getting Started: To use the driver, in your package that wishes to use the driver, run the following:
- Getting Started: npm install amazon-qldb-driver-nodejs
- Getting Started: The driver also has @aws-sdk/client-qldb-session, ion-js and jsbi as peer dependencies. Thus, they must also be dependencies of the package that will be using the driver as a dependency.
- Getting Started: npm install @aws-sdk/client-qldb-session

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-qldb-driver-nodejs/blob/master/README.md
- README SHA: f035c1ceffcc69f2d928d3781dc1429e4fd68d59
- Manifests: package.json
- Sampled source files: index.ts, src/Communicator.ts, src/errors/Errors.ts, src/integrationtest/SessionManagement.test.ts
- Git tree state: captured
- Evidence fingerprint: d13b8cebdd788526f612d5b1226ead4bc6c1776e6bd79f6e96c32e55dfd12b1b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
