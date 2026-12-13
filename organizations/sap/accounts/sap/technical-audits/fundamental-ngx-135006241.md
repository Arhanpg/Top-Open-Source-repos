# SAP/fundamental-ngx

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/fundamental-ngx
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:02:35+00:00

## Project purpose

**The official SAP-maintained Angular library for UI5 Web Components and the SAP design system.** Ships 1000+ components across 14 packages, targeting Angular 22+.

## Why this project is used

Fundamental Library for Angular is SAP Design System Angular component library

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, HTML, SCSS, JavaScript, Handlebars, Smarty, Shell, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @angular-devkit/build-angular, @angular-devkit/core, @angular-devkit/schematics, @angular/cdk, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/language-service, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @axe-core/playwright, @commitlint/cli, @commitlint/config-conventional, @fundamental-ngx/cdk, @fundamental-ngx/core, @fundamental-ngx/i18n, @fundamental-styles/common-css, @fundamental-styles/cx, @modelcontextprotocol/sdk, @nx/angular, @nx/devkit, @nx/eslint, @nx/eslint-plugin, @nx/jest, @nx/js, @nx/playwright, @nx/plugin, @nx/workspace, @playwright/test, @sap-theming/theming-base-content, @schematics/angular, @stackblitz/sdk, @swc-node/register, @swc/cli, @swc/core, @swc/helpers, @types/google.visualization, @types/jasmine, @types/jest, @types/marked, @types/node, @types/semver, @typescript-eslint/utils, @ui5/tooling-webc, @ui5/webcomponents, @ui5/webcomponents-ai, @ui5/webcomponents-base, @ui5/webcomponents-fiori, @ui5/webcomponents-icons, @ui5/webcomponents-icons-business-suite, @ui5/webcomponents-icons-tnt, @ui5/webcomponents-theming, angular-eslint, autoprefixer, compare-versions, conventional-changelog, conventional-changelog-angular, conventional-changelog-cli, conventional-recommended-bump, dayjs, enquirer, eslint, fast-equals, fast-glob, focus-trap, focus-visible, fs-extra, fundamental-styles, fuse.js, highlight.js, husky, intl-messageformat, jasmine-core, jasmine-spec-reporter, jest, jest-environment-jsdom, jest-environment-node, jest-extended, jest-preset-angular, jest-util, jsdom, jsonc-eslint-parser, lint-staged, lodash-es, marked, moment, ng-packagr, ngx-cva-test-suite, ngx-markdown, nx, playwright-core, postcss, postcss-preset-env, postcss-url, prettier, prettier-plugin-organize-imports, rxjs, semver, standard-version, tslib
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: libs/btp/navigation-menu/src/index.ts, libs/btp/search-field/src/index.ts, libs/btp/shared/src/index.ts, libs/btp/tool-header/src/index.ts

## Setup and usage

- Installation: Install the Angular CLI if you don't have it:
- Installation: npm install -g @angular/cli
- Installation: Create an Angular app if you don't have one:
- Installation: Then add the library:
- Installation: ng add @fundamental-ngx/core
- Installation: ng add handles everything automatically: peer dependencies, the core stylesheet, theming assets, and theming providers. It will prompt you to choose a theme — the default is sap_horizon.
- Installation: **Manual install** — if you are not using the Angular CLI, after installing all peer dependencies you must:
- Installation: 1. Add to angular.json styles:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/fundamental-ngx/blob/main/README.md
- README SHA: 3bf5d435ce906d9270e48ba9c0070777b7a0362e
- Manifests: package.json, libs/btp/package.json, libs/cdk/package.json, libs/core/package.json, libs/cx/package.json, libs/datetime-adapter/package.json
- Sampled source files: libs/btp/navigation-menu/src/index.ts, libs/btp/search-field/src/index.ts, libs/btp/shared/src/index.ts, libs/btp/tool-header/src/index.ts
- Git tree state: captured
- Evidence fingerprint: 3ef1e44868c41b43ce3aeb3fd2f50ef8ff17c8d23c35537638f2a595a7101b09

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
