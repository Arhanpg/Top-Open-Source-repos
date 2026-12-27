# microsoft/BotFramework-DirectLineJS

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BotFramework-DirectLineJS
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:01:48+00:00

## Project purpose

Client library for the Microsoft Bot Framework _Direct Line_ protocol.

## Why this project is used

JavaScript client library for Microsoft Bot Framework's Direct Line protocol

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/cli, @babel/core, @babel/plugin-transform-runtime, @babel/preset-env, @babel/preset-typescript, @babel/runtime, @testing-library/dom, @types/express, @types/jest, @types/node, @types/ws, babel-jest, babel-loader, babel-plugin-istanbul, babel-plugin-transform-inline-environment-variables, botframework-streaming, buffer, concurrently, dotenv, event-target-shim, express, get-port, global-agent, has-resolved, http-proxy, http-proxy-middleware, jest, jest-environment-jsdom, jsdom, jwt-decode, nock, on-error-resume-next, path-to-regexp, rimraf, rxjs, simple-update-in, typescript, url-search-params-polyfill, webpack, webpack-cli, ws
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/createDeferred.ts, src/dedupeFilenames.spec.js, src/dedupeFilenames.ts, src/directLine.mock.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Obtain security credentials for your bot:: 1. If you haven't already, register your bot.
- Obtain security credentials for your bot:: 2. Add a DirectLine (**not WebChat**) channel, and generate a Direct Line Secret. Make sure Direct Line 3.0 is enabled.
- Obtain security credentials for your bot:: 3. For testing you can use your Direct Line Secret as a security token, but for production you will likely want to exchange that Secret for a Token as detailed in the Direct Line documentation.
- Reporting Security Issues: Security issues and bugs should be reported privately, via email, to the Microsoft Security Response Center (MSRC) at secure@microsoft.com. You should receive a response within 24 hours. If for some reason you do not, please follow up via email to ensure we received your original message. Further information, including the MSRC PGP key, can be foun
- Reporting Security Issues: Copyright (c) Microsoft Corporation. All rights reserved.

## Evidence and provenance

- README: https://github.com/microsoft/BotFramework-DirectLineJS/blob/master/README.md
- README SHA: bc5cb152252c813b3cf9350c28bbbb5847dcf4ee
- Manifests: package.json
- Sampled source files: src/createDeferred.ts, src/dedupeFilenames.spec.js, src/dedupeFilenames.ts, src/directLine.mock.ts
- Git tree state: captured
- Evidence fingerprint: 3b875cf66b29a6015e6fdb5e4dd5bac97206239c68550c0c6c82e66800fa289f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
