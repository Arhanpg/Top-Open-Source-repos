# aws-samples/amazon-chime-sdk-classroom-demo

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-chime-sdk-classroom-demo
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:34:09+00:00

## Project purpose

This demo shows how to use the Amazon Chime SDK to build an online classroom in Electron and React. This demo will ship two packages to the end user, one for windows and another one for mac.

## Why this project is used

This demo shows how to use the Amazon Chime SDK to build an online classroom in Electron and React. This demo will ship two packages to the end user, one for windows and another one for mac.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, CSS, JavaScript, HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/core, @babel/plugin-proposal-class-properties, @babel/plugin-proposal-decorators, @babel/plugin-proposal-do-expressions, @babel/plugin-proposal-export-default-from, @babel/plugin-proposal-export-namespace-from, @babel/plugin-proposal-function-bind, @babel/plugin-proposal-function-sent, @babel/plugin-proposal-json-strings, @babel/plugin-proposal-logical-assignment-operators, @babel/plugin-proposal-nullish-coalescing-operator, @babel/plugin-proposal-optional-chaining, @babel/plugin-proposal-pipeline-operator, @babel/plugin-proposal-throw-expressions, @babel/plugin-syntax-dynamic-import, @babel/plugin-syntax-import-meta, @babel/plugin-transform-react-constant-elements, @babel/plugin-transform-react-inline-elements, @babel/plugin-transform-runtime, @babel/preset-env, @babel/preset-react, @babel/preset-typescript, @babel/register, @fortawesome/fontawesome-free, @hot-loader/react-dom, @teamsupercell/typings-for-css-modules-loader, @types/classnames, @types/history, @types/jest, @types/lodash, @types/node, @types/react, @types/react-dom, @types/react-modal, @types/react-redux, @types/react-router, @types/react-router-dom, @types/react-test-renderer, @types/redux-logger, @types/sinon, @types/tapable, @types/vfile-message, @types/webpack, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, amazon-chime-sdk-js, babel-core, babel-eslint, babel-jest, babel-loader, babel-plugin-dev-expression, babel-plugin-transform-react-remove-prop-types, chalk, classnames, concurrently, connected-react-router, core-js, cross-env, cross-spawn, css-loader, css-minimizer-webpack-plugin, detect-port, electron, electron-builder, electron-debug, electron-devtools-installer, electron-log, electron-rebuild, electron-updater, eslint, eslint-config-prettier, eslint-import-resolver-webpack, eslint-plugin-compat, eslint-plugin-import, eslint-plugin-jest, eslint-plugin-jsx-a11y, eslint-plugin-prettier, eslint-plugin-promise, eslint-plugin-react, eslint-plugin-react-hooks, fbjs-scripts, file-loader, history, husky, identity-obj-proxy, lint-staged, lodash, mini-css-extract-plugin, minimist, moment, opencollective-postinstall, prettier, rc-tooltip, react, react-dom, react-dropdown, react-hot-loader, react-intl, react-modal, react-redux
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: serverless/src/index.js, app/chime/ChimeSdkWrapper.ts, app/components/App.tsx, app/components/Chat.tsx

## Setup and usage

- Installation: To package this demo, there are two options available. The first option is to package the demo via Cloud9 and the second option is to package from the local machine.
- Installation: The two options are very similar in their internal working. On a high level the following steps are performed in the packaging of the demo:
- Installation: 1. CLI arguments are parsed and the installation of prerequisites is verified. yarn is installed globally in the environment.
- Installation: 2. For installation option 1, Cloud9 volume size might be increased.
- Installation: 3. S3 buckets are created.
- Installation: 4. sam packages the application.
- Installation: 5. sam deploys the application.
- Installation: 6. The output of the AWS cloudformation stack is retrieved.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-chime-sdk-classroom-demo/blob/master/README.md
- README SHA: 7650223423ebaf2010349506df555631769d5abf
- Manifests: package.json, app/package.json
- Sampled source files: serverless/src/index.js, app/chime/ChimeSdkWrapper.ts, app/components/App.tsx, app/components/Chat.tsx
- Git tree state: captured
- Evidence fingerprint: bb7aae35ae891b0d0ce80eaca7c0fc1804df653505866ef0c203054174a0eb70

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
