# Azure/UIAutomationFramework

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/UIAutomationFramework
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T20:55:38+00:00

## Project purpose

This is a fully extensible automation tool offering the capability to perform e2e testing of any website's user-interface by means of test cases auto-generated using a simple yaml spec file. We provide in-built ejs templates for various controls and navigation utilities which can be consumed to automate the UI experience.

## Why this project is used

This is a fully extensible automation tool offering the capability to perform e2e testing of any website's user-interface by means of test cases auto-generated using a simple yaml spec file. We provide in-built ejs templates for various controls and navigation utilities which can be consumed to automate the UI experience.

## Core features

- Built on top of Puppeteer: Built on top of Puppeteer
  - Evidence: README.md#Features
- Provides following controls out of the box:: Provides following controls out of the box:
  - Evidence: README.md#Features
- Extensibility to add controls and include/update their functions: Extensibility to add controls and include/update their functions
  - Evidence: README.md#Features
- Simple yaml spec file to auto-generate test cases: Simple yaml spec file to auto-generate test cases
  - Evidence: README.md#Features
- Templates for test-cases provided in ejs format: Templates for test-cases provided in ejs format
  - Evidence: README.md#Features
- Automate login into websites and use saved context for subsequent sessions: Automate login into websites and use saved context for subsequent sessions
  - Evidence: README.md#Features
- Capability to write and add custom test suites in typescript using mocha/chai to include in the automation in addition to auto-generated tests.: Capability to write and add custom test suites in typescript using mocha/chai to include in the automation in addition to auto-generated tests.
  - Evidence: README.md#Features
- Functionality to take screen-shots for failed test cases, which would help in debugging: Functionality to take screen-shots for failed test cases, which would help in debugging
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, Terra, Perl
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/chai, @types/dotenv, @types/ejs, @types/fs-extra, @types/jquery, @types/js-yaml, @types/lodash, @types/mocha, @types/puppeteer, @types/winston, chai, ejs, js-yaml, lodash, minimist, mocha, mochawesome, open, puppeteer, ts-mocha, ts-node, typescript, winston
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bootstrap.ts, Controls/BaseControl.ts, Controls/Button.ts, Controls/CreateNewDropdownButton.ts

## Setup and usage

- Getting Started: 1. Install all the required dependencies
- Getting Started: 2. (Optional) Login to the website
- Getting Started: 3. Auto-generate the test cases
- Getting Started: 5. View the test report
- Getting Started: Logs are present at ./UITesting.log

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/UIAutomationFramework/blob/develop/README.md
- README SHA: 62e32674b5bac21f89067908bcaefbcc1e9e6181
- Manifests: package.json
- Sampled source files: bootstrap.ts, Controls/BaseControl.ts, Controls/Button.ts, Controls/CreateNewDropdownButton.ts
- Git tree state: captured
- Evidence fingerprint: 8a29c553fd61b250e0535142c6cf74ee04b45028d0a11f13b976a9fe70e55c2c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
