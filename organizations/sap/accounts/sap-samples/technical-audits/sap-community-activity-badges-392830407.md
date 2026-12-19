# SAP-samples/sap-community-activity-badges

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/sap-community-activity-badges
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:03:42+00:00

## Project purpose

This service creates cards as images (svg or png) to display your SAP Community activity and achievements. Now you can share you SAP Community pride in other locations, such as you GitHub README. It also contains the service for the Devtoberfest 2021 Gameboard

## Why this project is used

Display your SAP Community public activity, badges, and Devtoberfest contest progress as graphical badges that you can add to any profile that allows for displaying of images, including your GitHub profile README.md.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript, Vue, HTML, EJS, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @cloudnative/health-connect, @eslint/js, @inquirer/search, @pinia/testing, @playwright/test, @sap-theming/theming-base-content, @sap/logging, @sap/textbundle, @types/node, @ui5/webcomponents, @ui5/webcomponents-fiori, @ui5/webcomponents-icons, @vitejs/plugin-vue, @vue/test-utils, accept-language-parser, concurrently, cors, debug, ejs, eslint, event-loop-lag, express, glob, got, jsdom, lodash, marked, mbt, multer, mustache, nocache, node-xlsx, nodemon, overload-protection, pinia, serve-favicon, sharp, swagger-jsdoc, swagger-ui-express, text-wrapper, then-request, typescript, upath, vite, vitest, vue, vue-i18n, vue-router, vue-tsc, wait-on, xml-escape
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: srv/app/profile-vue/src/i18n/index.ts, srv/app/profile-vue/src/router/index.ts, srv/index.js, srv/app/flp/boot.js

## Setup and usage

- Download and Installation: We have a hosted version of this service at https://devrel-tools-prod-scn-badges-srv.cfapps.eu10.hana.ondemand.com/. However the project is also setup so that you can host your own version (or forked version). An mta.yaml for the project is included and you can build the MTAR and deploy to SAP BTP, Cloud Foundry environment. Or you can use the pre-

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/sap-community-activity-badges/blob/main/README.md
- README SHA: 7bba6e28551abb825f616bf9a606c8528cf15c0b
- Manifests: package.json, .devcontainer/Dockerfile, srv/package.json, srv/app/profile-vue/package.json
- Sampled source files: srv/app/profile-vue/src/i18n/index.ts, srv/app/profile-vue/src/router/index.ts, srv/index.js, srv/app/flp/boot.js
- Git tree state: captured
- Evidence fingerprint: ccfc78f4872ad90b974bde7e32db126d5ccf27ae4467ba5a54bc3b4f360c80f1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
