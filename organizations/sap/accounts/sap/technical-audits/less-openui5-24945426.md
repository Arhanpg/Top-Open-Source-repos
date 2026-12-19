# SAP/less-openui5

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/less-openui5
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:18:38+00:00

## Project purpose

> Build OpenUI5 themes with Less.js.

## Why this project is used

Build OpenUI5 themes with Less.js.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, CSS, Less
- Frameworks/libraries: Unknown / not established
- Dependency names: @adobe/css-tools, @eslint/js, check-engine-light, eslint, eslint-config-google, eslint-plugin-jsdoc, globals, graceful-fs, knip, mime, mocha, nyc, sinon
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/index.js, lib/thirdparty/less/index.js, lib/Compiler.js, lib/diff.js

## Setup and usage

- Usage: var lessOpenUI5 = require('less-openui5');
- Usage: // Create a builder instance
- Usage: var builder = new lessOpenUI5.Builder();
- Usage: lessInput: '@var: #ffffff; .class { color: @var; float: left }'
- Usage: .then(function(result) {
- Usage: console.log(result.css); // => regular css
- Usage: console.log(result.cssRtl); // => mirrored css for right-to-left support
- Usage: console.log(result.variables); // => less variables with their values (only global ones)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/less-openui5/blob/main/README.md
- README SHA: 0cd8e24da6ba1e92754ac1dd94c0aa37f761cffe
- Manifests: package.json
- Sampled source files: lib/index.js, lib/thirdparty/less/index.js, lib/Compiler.js, lib/diff.js
- Git tree state: captured
- Evidence fingerprint: 6c66844095b10dee65d42c481182ad14d6ed8e58250e09607808477b6b9c54a4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
