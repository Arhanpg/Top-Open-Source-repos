# SAP/ui5-webcomponents-ngx

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/ui5-webcomponents-ngx
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:30:29+00:00

## Project purpose

> [!WARNING] > **This library is deprecated and no longer actively maintained.** > Please migrate to the Angular web component wrappers available in Fundamental NGX, which provide the actively maintained SAP alternative.

## Why this project is used

UI5 Web Components for Angular provides directives for each UI5 Web Component. The directives allow to easily build your Angular application following the SAP Design System.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, HTML, Shell, SCSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @angular-devkit/architect, @angular-devkit/build-angular, @angular-devkit/core, @angular-devkit/schematics, @angular-eslint/eslint-plugin, @angular-eslint/eslint-plugin-template, @angular-eslint/template-parser, @angular/animations, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/language-service, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @babel/core, @commitlint/cli, @commitlint/config-angular, @commitlint/config-conventional, @nx/angular, @nx/cypress, @nx/devkit, @nx/eslint, @nx/eslint-plugin, @nx/jest, @nx/js, @nx/plugin, @nx/storybook, @nx/workspace, @sap-ui/common-css, @schematics/angular, @storybook/addon-docs, @storybook/angular, @storybook/mdx2-csf, @types/fs-extra, @types/jest, @types/lodash, @types/node, @types/react, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @typescript-eslint/utils, @ui5/theming-ngx, @ui5/tooling-webc, @ui5/webcomponents, @ui5/webcomponents-ai, @ui5/webcomponents-base, @ui5/webcomponents-fiori, @ui5/webcomponents-icons, @ui5/webcomponents-icons-business-suite, @ui5/webcomponents-icons-tnt, @ui5/webcomponents-theming, @ui5/webcomponents-tools, ajv-formats, autoprefixer, conventional-changelog, conventional-changelog-angular, conventional-recommended-bump, cypress, eslint, eslint-config-prettier, eslint-plugin-cypress, eslint-plugin-storybook, fast-deep-equal, fast-glob, flatted, fundamental-styles, git-semver-tags, html-webpack-plugin, husky, jest, jest-environment-jsdom, jest-preset-angular, jest-util, jsonc-eslint-parser, lerna, lodash, ng-packagr, nx, patch-package, postcss, postcss-import, postcss-preset-env, postcss-url, prettier, prettier-plugin-organize-imports, react, react-dom, rxjs, semver, storybook, through2, ts-jest, ts-node, tslib, typescript, webpack
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: libs/angular-generator/src/index.ts, libs/angular-generator/src/lib/schematics/common-schematics/add-dependencies/index.ts, libs/angular-generator/src/lib/schematics/common-schematics/add-styles/index.ts, libs/angular-generator/src/lib/schematics/common-schematics/add-theming/index.ts

## Setup and usage

- Installation: npm install @ui5/webcomponents-ngx
- Installation: yarn add @ui5/webcomponents-ngx
- Usage: Import the module in your app.module.ts file:
- Usage: import { BrowserModule } from '@angular/platform-browser';
- Usage: import { NgModule } from '@angular/core';
- Usage: import { AppComponent } from './app.component';
- Usage: import { Ui5WebcomponentsModule } from '@ui5/webcomponents-ngx'; // here it is
- Usage: Ui5WebcomponentsModule

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/ui5-webcomponents-ngx/blob/main/README.md
- README SHA: f1f1a8dd1864903667ad8cf018612199ad7e21f7
- Manifests: package.json, libs/angular-generator/package.json, libs/fundamental-styles/package.json, libs/transformer/package.json, libs/ui5-angular-theming/package.json, libs/ui5-angular/package.json
- Sampled source files: libs/angular-generator/src/index.ts, libs/angular-generator/src/lib/schematics/common-schematics/add-dependencies/index.ts, libs/angular-generator/src/lib/schematics/common-schematics/add-styles/index.ts, libs/angular-generator/src/lib/schematics/common-schematics/add-theming/index.ts
- Git tree state: captured
- Evidence fingerprint: a322608659ccc9771970130f17d5ef0045ef93194bcf02944b6d64ac000d2c8a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
