# GoogleCloudPlatform/cloud-run-anthos-reference-web-app

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-anthos-reference-web-app
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:26:04+00:00

## Project purpose

**English** | Español

## Why this project is used

An opinionated set of best practices aimed at demonstrating a reference architecture for building a web application on Google Cloud using Cloud Run for Anthos.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Go, HTML, Shell, JavaScript, Makefile, SCSS, Mustache, Gherkin, CSS, Dockerfile, JSONiq
- Frameworks/libraries: Unknown / not established
- Dependency names: @angular-devkit/build-angular, @angular-material-extensions/password-strength, @angular/animations, @angular/cdk, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/fire, @angular/flex-layout, @angular/forms, @angular/material, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @cypress/webpack-preprocessor, @types/cypress-cucumber-preprocessor, @types/jasmine, @types/node, cloud.google.com/go/firestore, cloud.google.com/go/storage, codecov, codelyzer, cypress, cypress-cucumber-preprocessor, firebase, firebase-admin, firebase.google.com/go, github.com/google/go-cmp, github.com/google/uuid, github.com/gorilla/mux, google.golang.org/api, google.golang.org/grpc, jasmine-core, karma, karma-chrome-launcher, karma-coverage-istanbul-reporter, karma-jasmine, karma-jasmine-html-reporter, material-design-icons, moment, ngx-auth-firebaseui, npm-force-resolutions, rxjs, ts-loader, ts-node, tslib, tslint, typescript, webpack, zone.js
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: backend/user-service/src/index.ts, webui/cypress/plugins/index.js, webui/cypress/support/index.js, backend/api-service/src/api_alert_service.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Identity Platform for Auth and Firestore Setup: 1. [Enable Identity Platform][] for your project.
- Identity Platform for Auth and Firestore Setup: * This will create an OAuth 2.0 Client ID that can be used by the web application.
- Identity Platform for Auth and Firestore Setup: * This additionally creates a Firebase project where Cloud Firestore can be used.
- Identity Platform for Auth and Firestore Setup: 1. Authorize your custom domain in Identity Platform.
- Identity Platform for Auth and Firestore Setup: * In the GCP console, navigate to [Identity Platform > Settings][].
- Identity Platform for Auth and Firestore Setup: * Click on the **Security** tab.
- Identity Platform for Auth and Firestore Setup: * Add your custom domain under **Authorized Domains**.
- Identity Platform for Auth and Firestore Setup: 1. Authorize your OAuth 2.0 Client ID to be usable by your custom domain.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-anthos-reference-web-app/blob/main/README.md
- README SHA: 3f9a504918ba30447b083069af397dafcf83d92b
- Manifests: makefile, backend/go.mod, istio-auth/go.mod, webui/package.json, backend/api-service/Dockerfile, backend/user-service/Dockerfile
- Sampled source files: backend/user-service/src/index.ts, webui/cypress/plugins/index.js, webui/cypress/support/index.js, backend/api-service/src/api_alert_service.go
- Git tree state: captured
- Evidence fingerprint: 9dc8786701335768fc5a93233e406b033fb25a15c8afe3b4eb920636e1c5f77d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
