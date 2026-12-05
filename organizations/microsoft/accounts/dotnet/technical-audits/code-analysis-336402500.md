# dotnet/code-analysis

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/code-analysis
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:03:30+00:00

## Project purpose

This action runs the .NET code quality ("CAxxxx") and code style analyzers("IDExxxx") that ship with the .NET SDK.

## Why this project is used

This action runs the .NET code quality ("CAxxxx") and code style analyzers("IDExxxx") that ship with the .NET SDK.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/exec, @types/mocha, @types/node, @types/q, @types/sinon, ansi, argparse, benchmark, browserify, codecov.io, codemirror, escomplex-js, eslint, esprima, everything.js, fast-check, glob, grunt, grunt-contrib-uglify, grunt-contrib-watch, istanbul, js-yaml, json-diff, karma, karma-chrome-launcher, karma-detect-browsers, karma-edge-launcher, karma-firefox-launcher, karma-ie-launcher, karma-mocha, karma-safari-launcher, karma-safaritechpreview-launcher, karma-sauce-launcher, lodash, mocha, ndoc, node-tick-processor, regenerate, sinon, sprintf-js, temp, tslint, typescript, typescript-formatter, uglify-js, unicode-8.0.0, webpack
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/action.js, lib/msca-toolkit/msca-installer.js, lib/msca-toolkit/msca-toolkit.js, src/action.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: The .NET code analysis action is currently in beta and runs on the windows-latest queue, as well as Windows self hosted agents. ubuntu-latest support coming soon.

## Evidence and provenance

- README: https://github.com/dotnet/code-analysis/blob/main/README.md
- README SHA: d22ef53229a3b8c506eb3e56aefe9270f673bf6a
- Manifests: package.json, node_modules/argparse/package.json, node_modules/esprima/package.json, node_modules/js-yaml/package.json, node_modules/sprintf-js/package.json, node_modules/@actions/core/package.json
- Sampled source files: lib/action.js, lib/msca-toolkit/msca-installer.js, lib/msca-toolkit/msca-toolkit.js, src/action.ts
- Git tree state: captured
- Evidence fingerprint: 66269f129f81a76f84c8ad517c2eca43d27f1b0d5eca9ab2cb5dc22ec0164c70

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
