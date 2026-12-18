# siemens/swagger-editor

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/swagger-editor
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:10:36+00:00

## Project purpose

Swagger Editor uses Scarf to collect anonymized installation analytics. These analytics help support the maintainers of this library and ONLY run during installation. To opt out, you can set the scarfSettings.enabled field to false in your project's package.json:

## Why this project is used

Swagger Editor

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript, SCSS, HTML, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @asyncapi/avro-schema-parser, @asyncapi/openapi-schema-parser, @asyncapi/parser, @asyncapi/protobuf-schema-parser, @asyncapi/react-component, @codingame/esbuild-import-meta-url-plugin, @codingame/monaco-vscode-api, @commitlint/cli, @commitlint/config-conventional, @emotion/react, @emotion/styled, @esbuild-plugins/node-globals-polyfill, @mui/material, @playwright/test, @primer/octicons-react, @swagger-api/apidom-core, @swagger-api/apidom-json-pointer, @swagger-api/apidom-ls, @swagger-api/apidom-ns-api-design-systems, @swagger-api/apidom-ns-openapi-2, @swagger-api/apidom-ns-openapi-3-0, @swagger-api/apidom-ns-openapi-3-1, @swagger-api/apidom-ns-openapi-3-2, @swagger-api/apidom-parser-adapter-api-design-systems-json, @swagger-api/apidom-parser-adapter-api-design-systems-yaml, @swagger-api/apidom-parser-adapter-asyncapi-json-2, @swagger-api/apidom-parser-adapter-asyncapi-yaml-2, @swagger-api/apidom-parser-adapter-json, @swagger-api/apidom-parser-adapter-openapi-json-2, @swagger-api/apidom-parser-adapter-openapi-json-3-0, @swagger-api/apidom-parser-adapter-openapi-json-3-1, @swagger-api/apidom-parser-adapter-openapi-json-3-2, @swagger-api/apidom-parser-adapter-openapi-yaml-2, @swagger-api/apidom-parser-adapter-openapi-yaml-3-0, @swagger-api/apidom-parser-adapter-openapi-yaml-3-1, @swagger-api/apidom-parser-adapter-openapi-yaml-3-2, @swagger-api/apidom-parser-adapter-yaml-1-2, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, @vitest/coverage-v8, @vitest/eslint-plugin, axios, browserslist, buffer, chalk, classnames, copyfiles, cross-env, deep-extend, eslint, eslint-config-airbnb, eslint-config-prettier, eslint-plugin-no-only-tests, eslint-plugin-prettier, file-dialog, husky, immutable, js-file-download, js-yaml, jsdom, lint-staged, lodash, monaco-editor, monaco-marker-data-provider, postcss, postcss-normalize, postcss-preset-env, prettier, prop-types, react, react-collapse-pane, react-dom, react-dropzone, react-immutable-proptypes, react-modal, react-resize-detector, reselect, rimraf, rollup-plugin-polyfill-node, sass, serve, short-unique-id, source-map-explorer, start-server-and-test, styled-components, swagger-ui-react, typescript, vite, vite-plugin-eslint, vite-plugin-html, vite-plugin-static-copy, vite-plugin-svgr, vite-tsconfig-paths, vitest, vitest-canvas-mock, vscode
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/plugins/dialogs/index.js, src/plugins/dropdown-menu/index.js, src/plugins/dropzone/index.js, src/plugins/editor-content-fixtures/index.js

## Setup and usage

- Installation: Assuming prerequisites are already installed, SwaggerEditor npm package is installable and works with Node.js >= 12.22.0.
- Installation: You can install SwaggerEditor via npm CLI by running the following command:
- Installation: $ npm install swagger-editor@alpha
- Installation: > NOTE: when using bundler to build your project which is using swagger-editor@5 npm package,
- Installation: you might run into following Node.js error: Reached heap limit Allocation failed - JavaScript heap out of memory.
- Installation: It's caused by significant amount of code that needs to be bundled. This error can be resolved
- Installation: by extending the Node.js max heap limit: export NODE_OPTIONS="--max_old_space_size=4096".
- Usage: Use the package in your application:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/swagger-editor/blob/main/README.md
- README SHA: f3535e351340dfef55f57b8e446cd2a6d8675f7a
- Manifests: Dockerfile, package.json
- Sampled source files: src/plugins/dialogs/index.js, src/plugins/dropdown-menu/index.js, src/plugins/dropzone/index.js, src/plugins/editor-content-fixtures/index.js
- Git tree state: captured
- Evidence fingerprint: a9bd3b5373fd577cdfd74412ed08bc7e85244203ed34c0c00b6e484b73ef62df

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
