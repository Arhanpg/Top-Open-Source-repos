# awslabs/aws-greengrass-labs-node-red-app-cli

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-node-red-app-cli
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:32:49+00:00

## Project purpose

A CLI tool that create Greengrass v2 components from your Node-RED flows.

## Why this project is used

A CLI tool that create Greengrass v2 components from your Node-RED flows.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-ec2, @aws-sdk/client-greengrassv2, @aws-sdk/client-iot, @aws-sdk/client-s3, @aws-sdk/credential-provider-ini, @aws-sdk/lib-storage, @types/archiver, @types/bcrypt, @types/inquirer, @types/jest, @types/listr, @types/semver, @types/tmp, archiver, arg, bcrypt, chalk, commander, execa, inquirer, jest, listr2, node-red-contrib-aws, node-red-contrib-aws-stream-manager, semver, tmp, ts-jest, yaml
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/index.js, src/index.ts, lib/awsclient.test.d.ts, lib/awsclient.test.js

## Setup and usage

- Installation: You can run this tool via npx or by cloning the repo locally.
- Usage: Node-RED applications can be created and deployed in 4 simple steps:
- Usage: 1. Launch Node-RED on your development machine (laptop, VM, cloud instance) either via docker or from the host
- Usage: 1. Design you application in Node-RED as one or multiple flows
- Usage: 1. Deploy the flows locally
- Usage: For installing and running Node-RED and creating flows, please refer to Node-RED documentation.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-node-red-app-cli/blob/main/README.md
- README SHA: 10c2d4b87cdc1973d9e2b9709b760e71df143115
- Manifests: package.json, examples/aws-services/data/package.json, examples/basic/data/package.json, examples/stream-manager/data/package.json
- Sampled source files: lib/index.js, src/index.ts, lib/awsclient.test.d.ts, lib/awsclient.test.js
- Git tree state: captured
- Evidence fingerprint: 46227488f0eb958ca1cb834a9340e5b48996b827791c21fc9fa6344b3802e266

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
