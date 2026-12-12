# awslabs/amazon-qldb-driver-js

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-qldb-driver-js
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:27:14+00:00

## Project purpose

This is the JavaScript driver for Amazon Quantum Ledger Database (QLDB), which allows JavaScript and TypeScript developers to access AmazonQLDB in their Node.js, web, and mobile web applications.

## Why this project is used

A JavaScript implementation of a driver for Amazon QLDB.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/chai, @types/chai-as-promised, @types/mocha, @types/node, @types/sinon, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-sdk, chai, chai-as-promised, cross-env, eslint, eslint-plugin-jsdoc, grunt, ion-hash-js, ion-js, jsbi, mocha, mocha-param, nyc, semaphore-async-await, sinon, ts-node, typedoc, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.ts, src/Communicator.ts, src/errors/Errors.ts, src/integrationtest/SessionManagement.test.ts

## Setup and usage

- Usage with TypeScript 3.8.x: Development of the driver requires TypeScript 3.8.x. It will be automatically installed as a dependency. It is also recommended to use TypeScript when using the driver.
- Usage with TypeScript 3.8.x: Please see the link below for more detail on TypeScript 3.8.x:
- Getting Started: To use the driver, in your package that wishes to use the driver, run the following:
- Getting Started: npm install amazon-qldb-driver-js
- Getting Started: The driver also has aws-sdk, ion-js and jsbi as peer dependencies. Thus, they must also be dependencies of the package that will be using the driver as a dependency.
- Getting Started: Then from within your package, you can now use the driver by importing it. This example shows usage in TypeScript specifying the QLDB ledger name and a specific region:
- Getting Started: const { CognitoIdentityClient } = require("@aws-sdk/client-cognito-identity");
- Getting Started: import { QldbDriver } from "amazon-qldb-driver-js";

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-qldb-driver-js/blob/main/README.md
- README SHA: ee63208bf4f3b5ba1b7308c16eafd84900e749ac
- Manifests: package.json
- Sampled source files: index.ts, src/Communicator.ts, src/errors/Errors.ts, src/integrationtest/SessionManagement.test.ts
- Git tree state: captured
- Evidence fingerprint: 09e981501ab779266df0ff523a23ee89aa262b93cbea597f69f6fc2dc136bcc7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
