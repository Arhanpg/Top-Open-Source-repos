# GoogleCloudPlatform/agent-assist-integrations

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/agent-assist-integrations
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:46:36+00:00

## Project purpose

The Agent Assist modules are a set of pre-built, customizable UI components that can be embedded in any web application to surface Google Agent Assist suggestions. These are made available as a set of JavaScript Web Components and services hosted on Google's GStatic domain. In addition to the components themselves, a set of reference implementations will also be provided that will demonstrate how the modules can be integrated into select agent desktop platforms.

## Why this project is used

The Agent Assist modules are a set of pre-built, customizable UI components that can be embedded in any web application to surface Google Agent Assist suggestions. These are made available as a set of JavaScript Web Components and services hosted on Google's GStatic domain. In addition to the components themselves, a set of reference implementations will also be provided that will demonstrate how the modules can be integrated into select agent desktop platforms.

## Core features

- Payload for snackbar notification actions. Allows users to configure snackbar: Payload for snackbar notification actions. Allows users to configure snackbar
  - Evidence: README.md#SuggestionFeatureType
- message, dismiss button text, and dismiss callback.: message, dismiss button text, and dismiss callback.
  - Evidence: README.md#SuggestionFeatureType

## Technology stack

- Languages: Python, TypeScript, JavaScript, Shell, HTML, HCL, EJS, CSS, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, Flask-Cors, Flask-SocketIO, Jinja2, MarkupSafe, PyJWT, Werkzeug, aiohttp, async-timeout, attrs, axios, bidict, cachetools, certifi, chardet, charset-normalizer, click, eslint, google-api-core, google-auth, google-cloud-dialogflow, google-cloud-secret-manager, googleapis-common-protos, grpcio, gunicorn, h11, idna, itsdangerous, json5, lodash, multidict, npm-run-all2, packaging, prompt, proto-plus, protobuf, pyasn1, pyasn1-modules, pyparsing, python-engineio, python-socketio, redis, requests, rsa, semver, shelljs, simple-websocket, six, twilio-cli, typing-extensions, urllib3, wsproto, yarl
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: liveperson/proxy-server/src/app.ts, liveperson/proxy-server/src/helpers/index.ts, liveperson/proxy-server/src/routers/auth/index.ts, liveperson/proxy-server/src/routers/v2beta1/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/agent-assist-integrations/blob/main/README.md
- README SHA: f2b3661f499c8f47c4ec178d6f068eddaa086d40
- Manifests: twilioflex/package.json, aa-integration-backend/cloud-pubsub-interceptor/Dockerfile, aa-integration-backend/cloud-pubsub-interceptor/requirements.txt, aa-integration-backend/ui-connector/Dockerfile, aa-integration-backend/ui-connector/requirements.txt, genesyscloud/frontend/Dockerfile
- Sampled source files: liveperson/proxy-server/src/app.ts, liveperson/proxy-server/src/helpers/index.ts, liveperson/proxy-server/src/routers/auth/index.ts, liveperson/proxy-server/src/routers/v2beta1/index.ts
- Git tree state: captured
- Evidence fingerprint: 5bcc6fef8babcf60c57780395e0ab95d95805633511666f43746986d4468ba2e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
