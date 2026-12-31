# google/conversion-audit

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/conversion-audit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:50:37+00:00

## Project purpose

The Conversion Tag Audit Tool is a Chrome extension that crawls a website and generates a gTag (Google Analytics, Google Ads and Floodlight event tags) report by monitoring network traffic from the page.

## Why this project is used

The Conversion Tag Audit Tool is a Chrome extension that crawls a website and generates a gTag (Google Analytics, Google Ads and Floodlight event tags) report by monitoring network traffic from the page.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, HTML, CSS, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @angular-devkit/build-angular, @angular/animations, @angular/cdk, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/material, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @types/chrome, @types/jasmine, @types/node, @types/uuid, jasmine-core, karma, karma-chrome-launcher, karma-coverage, karma-jasmine, karma-jasmine-html-reporter, rxjs, tslib, typescript, uuid, zone.js
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/build.sh, app/karma.conf.js, app/src/app/app-routing.module.ts, app/src/app/app.component.spec.ts

## Setup and usage

- 1. Installation: 1. Clone this repository using git clone https://github.com/google/conversion-audit.git or git clone git@github.com:google/conversion-audit.git if SSH has been setup. More details on how
- 1. Installation: to set it up here -> Setup SSH. The code can also be downloaded as ZIP using the green **Code** button at the top.
- 1. Installation: 2. In order to load the Chrome extension correctly, all the Angular files need to be built into bundles in a single folder with the required HTML, JS, CSS and manifest files that will used by the extension. In case the tool is used out of the box,
- 1. Installation: a **dist** folder has already been generated under the **app** folder. This is the folder that will be loaded in the Chrome Extensions page.
- 1. Installation: 3. Open a Chrome browser window, navigate the extensions management page by browsing to: chrome://extensions/
- 1. Installation: 4. On the top right of the page flip the "Developer Mode" switch to on.
- 1. Installation: 5. At the top of the page, on the left, click the “Load Unpacked Extension ...” button.
- 1. Installation: 6. Go to the **app** folder and then select the **dist** folder.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/conversion-audit/blob/main/README.md
- README SHA: 1336ec61f791fb13f55f671a23e01aad01a61fa7
- Manifests: app/package.json
- Sampled source files: app/build.sh, app/karma.conf.js, app/src/app/app-routing.module.ts, app/src/app/app.component.spec.ts
- Git tree state: captured
- Evidence fingerprint: 76e4a94db43c7b35a3f8a7bd367cba60ef2058a5f08db3af2492b32a3b61fb90

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
