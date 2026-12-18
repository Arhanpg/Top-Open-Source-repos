# awslabs/amplify-mobilehub-migrator

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amplify-mobilehub-migrator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:59:49+00:00

## Project purpose

A plugin to migrate existing AWS Mobile Hub projects to be used with the Amplify CLI. This plugin is officially supported by the AWS Mobile team. With this plugin, you will be able to: 1. Re-use resources created by Mobile Hub in the Amplify CLI (compatible with Amplify CLI version > 4.29.3) 2. Leverage Amplify CLI functionality such as GraphQL APIs (provisioned by AWS AppSync), GraphQL transform, and the Codegen functionality.

## Why this project is used

A plugin to migrate existing AWS Mobile Hub projects to be used with the Amplify CLI

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk, eslint, eslint-config-airbnb-base, eslint-plugin-import, fs-extra, handlebars, inquirer, lodash, mem, minimist, node-fetch, ora
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.js, commands/import.js, extensions/import-helper.js, extensions/import-project.js

## Setup and usage

- Installation Guide: To get started, make sure you've installed the Amplify CLI. Please refer to the getting started guide on GitHub.
- Installation Guide: npm install -g @aws-amplify/cli
- Installation Guide: After installing the official CLI you now have to install this plugin on your local machine.
- Installation Guide: git clone https://github.com/awslabs/amplify-mobilehub-migrator.git
- Installation Guide: cd amplify-mobilehub-migrator && npm install
- Installation Guide: Then simply input absolute directory of root path for amplify-mobilehub-migrator. This will add amplify-mobile-hub-migrator as a plugin to Amplify CLI.
- Usage: 1. **Create a new directory or use existing project directory.**
- Usage: mkdir amplify-project && cd amplify-project

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amplify-mobilehub-migrator/blob/master/README.md
- README SHA: de921669124152f2c5575c5569694a1bf3ad88d7
- Manifests: package.json
- Sampled source files: index.js, commands/import.js, extensions/import-helper.js, extensions/import-project.js
- Git tree state: captured
- Evidence fingerprint: a57958de9ff7ad8a2f3f2201c0a23a914e979c5842006e279b46b42e3f775e7e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
