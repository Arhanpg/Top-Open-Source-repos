# GoogleCloudPlatform/dialogflow-integrations

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dialogflow-integrations
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T10:05:22+00:00

## Project purpose

The purpose of this documentation is to set up an integration deployment to connect your existing Dialogflow agent to various third party chat service platforms.

## Why this project is used

Dialogflow integrations with multiple platforms including KIK, Skype, Spark, Twlio, Twitter and Viber

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript, Jupyter Notebook, Go, Python, CSS, Shell, Dockerfile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @cmdotcom/text-sdk, @kikinteractive/kik, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/styled-components, axios, chai, dialogflow, documentation, eslint, express, lodash, mocha, nyc, parcel-bundler, pluralize, prettier, react, react-dom, react-scripts, request, request-promise, require, styled-components, typescript, web-vitals, xml2js
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dialogflow-messenger/src/index.js, salesforce/lib/index.js, ts/src/slack/index.ts, ts/src/twilio/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform-specific Instructions: The integration requires platform credentials from the intended platform to function properly.
- Platform-specific Instructions: Follow the steps in the README file in the relevant platform subdirectory to obtain the credentials and setup the server.js file to deploy and start the integration:
- Platform-specific Instructions: - CM.com (SMS and WhatsApp Business)
- Platform-specific Instructions: - Twilio IP Messaging
- Platform-specific Instructions: - Twilio (Text Messaging)

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dialogflow-integrations/blob/master/README.md
- README SHA: 458482fd2ff019dce65da9066e0e3a55978ad080
- Manifests: Dockerfile, botlib/package.json, cm/package.json, dialogflow-messenger/package.json, kik/package.json, salesforce/package.json
- Sampled source files: dialogflow-messenger/src/index.js, salesforce/lib/index.js, ts/src/slack/index.ts, ts/src/twilio/index.ts
- Git tree state: captured
- Evidence fingerprint: e32c200ce2d40dc296e329e8428bf21a7b14d0f84aa5a1dfc22a393016b915fe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
