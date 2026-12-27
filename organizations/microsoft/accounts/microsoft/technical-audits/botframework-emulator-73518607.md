# microsoft/BotFramework-Emulator

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BotFramework-Emulator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:03:01+00:00

## Project purpose

**Bot Framework Emulator being retired in favor of Agents Playground**

## Why this project is used

A desktop application that allows users to locally test and debug chat bots built with the Bot Framework SDK.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, SCSS, JavaScript, CSS, HTML, NSIS, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/core, @babel/plugin-proposal-class-properties, @babel/plugin-proposal-decorators, @babel/plugin-proposal-object-rest-spread, @babel/plugin-transform-react-jsx, @babel/plugin-transform-runtime, @babel/preset-env, @babel/preset-typescript, @babel/runtime, @bfemulator/app-shared, @bfemulator/client, @bfemulator/extension-json, @bfemulator/extension-luis, @bfemulator/extension-qnamaker, @bfemulator/extension-qnamaker-client, @bfemulator/sdk-client, @bfemulator/sdk-shared, @bfemulator/ui-react, @electron/get, @electron/rebuild, @electron/remote, @microsoft/bf-chatdown, @monaco-editor/react, @teamsupercell/typings-for-css-modules-loader, @types/async, @types/chokidar, @types/deep-diff, @types/enzyme, @types/formidable, @types/fs-extra, @types/jest, @types/jsonwebtoken, @types/keytar, @types/lscache, @types/mkdirp, @types/node, @types/react, @types/react-dom, @types/request, @types/restify, @types/semver, @types/ws, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @uifabric/icons, @uifabric/merge-styles, @uifabric/styling, @webpack-cli/serve, applicationinsights, asar-integrity, babel-eslint, babel-jest, babel-loader, babel-preset-react-app, base64url, botbuilder, botframework-config, botframework-schema, botframework-webchat, botframework-webchat-core, chalk, chokidar, command-line-args, concurrently, copy-webpack-plugin, core-js, coveralls, cross-env, css-loader, deep-diff, del, dotenv, electron, electron-builder, electron-updater, enzyme, enzyme-adapter-react-16, eslint, eslint-config-prettier, eslint-config-standard, eslint-plugin-import, eslint-plugin-node, eslint-plugin-notice, eslint-plugin-prettier, eslint-plugin-promise, eslint-plugin-react, eslint-plugin-security, eslint-plugin-standard, extract-zip, fancy-log, file-loader, formidable, fs-extra, got, http-status-codes, https-proxy-agent, husky, jest, jest-environment-jsdom, jest-fetch-mock, jsonwebtoken, keytar, license-list, lint-staged, markdown-it, mkdirp, moment, monaco-editor, monaco-editor-webpack-plugin, ncp, node-fetch, node-uuid, nodemon, npm-run-all, npmlog, prettier, react, react-app-rewired, react-dom, react-hot-loader
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/app/client/src/commands/index.ts, packages/app/client/src/state/helpers/index.ts, packages/app/client/src/state/index.ts, packages/app/client/src/state/middleware/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Supported platforms: **Note for Linux users:**
- Supported platforms: The Emulator leverages a library that uses libsecret so you may need to install it before running npm install.
- Supported platforms: Depending on your distribution, you will need to run the following command:
- Supported platforms: Debian/Ubuntu: sudo apt-get install libsecret-1-dev
- Supported platforms: Red Hat-based: sudo yum install libsecret-devel
- Supported platforms: Arch Linux: sudo pacman -S libsecret
- Reporting Security Issues: Security issues and bugs should be reported privately, via email, to the Microsoft Security Response Center (MSRC) at secure@microsoft.com. You should receive a response within 24 hours. If for some reason you do not, please follow up via email to ensure we received your original message. Further information, including the MSRC PGP key, can be foun
- Reporting Security Issues: Copyright (c) Microsoft Corporation. All rights reserved.

## Evidence and provenance

- README: https://github.com/microsoft/BotFramework-Emulator/blob/main/README.md
- README SHA: 87d2a2db00c6628e1d8595e94b775371e8659928
- Manifests: package.json, packages/tools/package.json, packages/app/client/package.json, packages/app/main/package.json, packages/app/shared/package.json, packages/extensions/json/package.json
- Sampled source files: packages/app/client/src/commands/index.ts, packages/app/client/src/state/helpers/index.ts, packages/app/client/src/state/index.ts, packages/app/client/src/state/middleware/index.ts
- Git tree state: captured
- Evidence fingerprint: 2ede9a5a0b3c8c3d222cc0ddb8ebda2b34c397dd9d44355d5897bf8b802a5c51

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
