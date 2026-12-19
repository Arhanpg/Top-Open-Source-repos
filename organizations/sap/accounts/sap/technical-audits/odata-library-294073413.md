# SAP/odata-library

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/odata-library
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:27:02+00:00

## Project purpose

A NodeJS library to access OData services provided by the Netweaver server.

## Why this project is used

Javascript library for processing OData protocol and developing OData clients.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, eslint, http-parser-js, husky, jsdom, lodash, mocha, nodemon, nyc, prettier, proxyquire, simple-git, sinon, tough-cookie, typescript, xml2js
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.js, @types/lib/agent/Agent.d.ts, @types/lib/agent/authentication.d.ts, @types/lib/agent/authentication/basic.d.ts

## Setup and usage

- Installation: $ npm install @sap_oss/odata-library
- Getting Started: const Service = require("@sap_oss/odata-library").Service;
- Getting Started: let service = new Service(
- Getting Started: "https://username:password@localhost/path/to/service/"
- Getting Started: return service.Entity_Set_Name.get(1);

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/odata-library/blob/master/README.md
- README SHA: 9f2a749f6aa9dd1a0aa3a089ed39a3bcc3aa2ebe
- Manifests: package.json
- Sampled source files: index.js, @types/lib/agent/Agent.d.ts, @types/lib/agent/authentication.d.ts, @types/lib/agent/authentication/basic.d.ts
- Git tree state: captured
- Evidence fingerprint: 1260442e36b68d04d1f80fe35c2a44ac5ea040cfa3f2d8afac3bebf6a5f4c571

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
