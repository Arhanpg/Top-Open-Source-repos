# SAP/fundamental-react

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/fundamental-react
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:05:14+00:00

## Project purpose

The fundamental-react library is a set of React components built using SAP Fundamental Styles.

## Why this project is used

React implementation of the reusable component library designed in Fundamental Library Styles

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, SCSS, HTML, CSS, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/cli, @babel/core, @babel/node, @babel/plugin-proposal-class-properties, @babel/plugin-proposal-object-rest-spread, @babel/plugin-transform-react-constant-elements, @babel/plugin-transform-runtime, @babel/preset-env, @babel/preset-react, @babel/runtime-corejs3, @commitlint/cli, @commitlint/config-conventional, @popperjs/core, @pxblue/storybook-rtl-addon, @sap-theming/theming-base-content, @size-limit/preset-big-lib, @storybook/addon-a11y, @storybook/addon-cssresources, @storybook/addon-essentials, @storybook/addon-knobs, @storybook/addon-storyshots, @storybook/addon-storyshots-puppeteer, @storybook/addon-storysource, @storybook/components, @storybook/react, @storybook/source-loader, @storybook/theming, @testing-library/jest-dom, @wojtekmaj/enzyme-adapter-react-17, babel-eslint, babel-jest, babel-loader, babel-plugin-client-only-require, babel-plugin-named-asset-import, babel-plugin-require-context-hook, babel-plugin-transform-react-remove-prop-types, babel-preset-react-app, chain-function, classnames, core-js, cross-env, css-loader, enzyme, eslint, eslint-loader, eslint-plugin-compat, eslint-plugin-ie11, eslint-plugin-import, eslint-plugin-jsx-a11y, eslint-plugin-local-rules, eslint-plugin-loosely-restrict-imports, eslint-plugin-react, eslint-plugin-react-hooks, fs-extra, fundamental-styles, gh-pages, github-assistant, hoist-non-react-statics, husky, jest, jest-puppeteer, keycode, moment, node-sass, prettier, prop-types, puppeteer, react, react-dom, react-foco, react-focus-lock, react-overlays, react-popper, react-required-if, react-router-dom, react-syntax-highlighter, react-test-renderer, rimraf, sass-loader, shortid, size-limit, standard-version, start-server-and-test, story-description-loader, style-loader, stylelint, stylelint-config-prettier, stylelint-prettier, tabbable, tocbot, typescript, webpack-merge
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.js, .storybook/static/assets/index.js, src/ActionBar/__stories__/ActionBar.stories.js, src/ActionBar/ActionBar.js

## Setup and usage

- Getting Started: For an existing react application, follow the steps below:
- Getting Started: 1. Install fundamental-react.
- Getting Started: npm install fundamental-react
- Getting Started: 1. All components are currently packaged together with their respective css, you will need to edit your webpack configuration to handle these files. See css-loader.
- Getting Started: 1. Import components as needed. See Component Documentation for examples and API details.
- Getting Started: import { MessageStrip } from 'fundamental-react/lib/MessageStrip';
- Getting Started: import { MessageStrip } from 'fundamental-react';
- Getting Started: > **NOTE:** Importing from specific component is recommended. Doing so will bring in only the component you are using instead of the whole library, which will reduce your bundle size significantly.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/fundamental-react/blob/main/README.md
- README SHA: 36f167588dc4d9fcb9b9cdd778891b7dc998d379
- Manifests: package.json
- Sampled source files: src/index.js, src/ActionBar/__stories__/ActionBar.stories.js, src/ActionBar/ActionBar.js
- Git tree state: captured
- Evidence fingerprint: 43efc965a1a13a2a22beb4686d26f64bbcd58c69fe6dd9900c474a479536e7b8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
