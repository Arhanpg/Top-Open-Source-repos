# microsoft/BotFramework-WebChat

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BotFramework-WebChat
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T10:01:42+00:00

## Project purpose

Web Chat is a customizable, accessible chat UI for the web. Add it to any page with a tag, or install it from npm and use it as a React component. It renders the conversation with your bot over Direct Line (Azure Bot Service), Direct Line Speech, or any chat adapter you plug in: text, Markdown, cards, attachments, speech, and livestreamed responses.

## Why this project is used

A highly-customizable web-based client for Azure Bot Services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HTML, TypeScript, JavaScript, CSS, Makefile, Shell, Dockerfile, Pug
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/core, @babel/plugin-transform-runtime, @babel/preset-env, @babel/preset-react, @babel/preset-typescript, @babel/runtime, @biomejs/biome, @happy-dom/jest-environment, @jridgewell/sourcemap-codec, @msinternal/botframework-webchat-api-graph, @msinternal/botframework-webchat-api-middleware, @msinternal/botframework-webchat-base, @msinternal/botframework-webchat-cldr-data, @msinternal/botframework-webchat-react-hooks, @msinternal/botframework-webchat-react-valibot, @msinternal/botframework-webchat-redux-store, @msinternal/botframework-webchat-tsconfig, @msinternal/vibe-grep, @testduet/given-when-then, @testing-library/react, @types/dom-speech-recognition, @types/jest, @types/node, @types/react, @types/react-dom, @types/semver, @types/use-sync-external-store, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, babel-jest, babel-plugin-istanbul, babel-plugin-transform-inline-environment-variables, botframework-webchat-core, chalk, concurrently, core-js, cross-env, diff, dotenv, dtsroll, escape-string-regexp, eslint, eslint-config-prettier, eslint-plugin-import, eslint-plugin-local-rules, eslint-plugin-node, eslint-plugin-prettier, eslint-plugin-react, eslint-plugin-react-hooks, eslint-plugin-security, get-port, global-agent, globalize, globalize-compiler, handler-chain, husky, iana-tz-data, iter-fest, jest, jest-image-snapshot, keep-a-changelog, lightningcss, lint-staged, lolex, math-random, minimatch, node-dev, nodemon, prettier, react, react-chain-of-responsibility, react-dom, react-wrap-with, read-package-up, read-pkg, redux, rollup-plugin-sourcemaps2, selenium-webdriver, simple-update-in, strip-ansi, tsdown, type-fest, typescript, unplugin-lightningcss, use-reduce-memo, use-ref-from, valibot
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __tests__/bundlers/esbuild/src/app.js, __tests__/bundlers/esbuild/src/index.js, __tests__/bundlers/vite/src/app.js, __tests__/bundlers/vite/src/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Browser compatibility: Web Chat supports the latest 2 versions of modern browsers like Chrome, Microsoft Edge, and FireFox.
- Browser compatibility: Starting from 4.16.0, Internet Explorer is no longer supported. 4.15.9 is the last version which supports Internet Explorer 11 in limited fashion.
- Browser compatibility: Despite its name, webchat-es5.js is not ES5 and does not run on Internet Explorer 11. It is the full bundle plus polyfills for some newer built-ins, such as fetch and Promise. It is built for the same JavaScript version as webchat.js and supports the same browsers.
- Reporting Security Issues: View the security documentation to learn more about reporting security issues.

## Evidence and provenance

- README: https://github.com/microsoft/BotFramework-WebChat/blob/main/README.md
- README SHA: 528a3ee7dbc18a86f595db11edfd546bfe64b22a
- Manifests: package.json, samples/package.json, __tests__/bundlers/Dockerfile, packages/api-graph/package.json, packages/api-middleware/package.json, packages/api/package.json
- Sampled source files: __tests__/bundlers/esbuild/src/app.js, __tests__/bundlers/esbuild/src/index.js, __tests__/bundlers/vite/src/app.js, __tests__/bundlers/vite/src/index.js
- Git tree state: captured
- Evidence fingerprint: b5c84bf8603ed1c20be175e99011097e3a765adc70b45e1318d9fe3f7c08ccf2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
