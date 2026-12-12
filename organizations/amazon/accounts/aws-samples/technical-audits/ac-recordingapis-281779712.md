# aws-samples/ac-recordingapis

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/ac-recordingapis
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:16:17+00:00

## Project purpose

This demo shows how you can leverage Amazon Connect api's to start/stop/pause/resume call recordings when the agent is on call with the customer. These api's come very handy, when accepting PCI/PII type of data from the customers, where agent can manually pause/resume or programatically pause/resume the recording. The sample html page demo's shows both versions.

## Why this project is used

Amazon Connect API's for start/stop/pause/resume a voice call recording

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: aws, sdk
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: recording-lambda/index.js, website-creator/index.js, website-creator/js/clipboard.min.js, website-creator/website-helper.js

## Setup and usage

- Usage: Ensure you are under directory "recording-lambda"
- Usage: Run this command to init npm
- Usage: Run this command to install the latest version aws-sdk and nodejs modules
- Usage: npm install --save aws-sdk
- Usage: Use sam to build, invoke and deploy the function.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/ac-recordingapis/blob/master/README.md
- README SHA: 591694134a4354392fbb62169d470d1f3d7c0773
- Manifests: recording-lambda/package.json, website-creator/package.json
- Sampled source files: recording-lambda/index.js, website-creator/index.js, website-creator/js/clipboard.min.js, website-creator/website-helper.js
- Git tree state: captured
- Evidence fingerprint: 5e35d7b572caba6f107ae9688f29b13f57ce8b7d249924d6f5639c0dfa2c6d8c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
