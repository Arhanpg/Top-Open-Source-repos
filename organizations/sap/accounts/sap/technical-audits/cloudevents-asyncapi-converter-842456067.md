# SAP/cloudevents-asyncapi-converter

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cloudevents-asyncapi-converter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:17:21+00:00

## Project purpose

*Converter for CloudEvents to AsyncAPI* is a Node.js library and CLI application that converts any event payload conforming to the CloudEvents specification into an AsyncAPI catalog which can be used in an ABAP environment to generate an Event Consumption Model.

## Why this project is used

CloudEvents payload to AsyncAPI conversion tool for ABAP, written in TypeScript

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, esbuild, jest, jest-esbuild, typescript, yargs
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/index.ts, lib/asyncapi.ts, lib/cloudevents.ts, lib/converter.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: The payload converter only generates a rough AsyncAPI catalog solely based on the CloudEvents payload by inferring data types in a naïve manner. Consequently, it exhibits some limitations that require manual adjustments to the payload prior to conversion or to the resulting catalog.
- Limitations: * Properties with value null or empty objects {} in the payload are currently rejected by the converter.
- Limitations: * String properties are not analyzed with regards to their data format and have none assigned.
- Limitations: * Numeric properties always receive the data format decimal by the converter.
- Limitations: * Arrays of mixed types are not supported; only the type of the first item is considered.
- Limitations: * For compositions of objects, the converter is currently unable to link parent and child schemas through references. Instead, it treats them independently of each other.
- Limitations: Suppose your payload has nested schemas like the ComplexCollection below, containing objects of the type Complex.
- Limitations: "ComplexCollection": [

## Evidence and provenance

- README: https://github.com/SAP/cloudevents-asyncapi-converter/blob/main/README.md
- README SHA: 15326e147decf34e84c9d39b138ad1624c97f5f5
- Manifests: package.json
- Sampled source files: lib/index.ts, lib/asyncapi.ts, lib/cloudevents.ts, lib/converter.ts
- Git tree state: captured
- Evidence fingerprint: cc3e7357ee3d2cc6e959642d8a61b73888a55222ef057b61f3ac1398fafb12eb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
