# amazon-archives/aws-serverless-auth-reference-app

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-serverless-auth-reference-app
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T16:04:52+00:00

## Project purpose

**SpaceFinder** is a reference mobile app that allows users to book conference rooms, work desks, and other shared resources. The app showcases **serverless authentication and authorization** using the AWS platform.

## Why this project is used

Serverless reference app and backend API, showcasing authentication and authorization patterns using Amazon Cognito, Amazon API Gateway, AWS Lambda, and AWS IAM.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, HTML, CSS, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/http, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/tsc-wrapped, @ionic-native/browser-tab, @ionic-native/core, @ionic-native/deeplinks, @ionic-native/image-picker, @ionic-native/splash-screen, @ionic-native/status-bar, @ionic/app-scripts, @ionic/storage, archiver, aws-sdk, bunyan, bunyan-prettystream, chai, cordova-android, cordova-ios, cordova-plugin-browsertab, cordova-plugin-compat, cordova-plugin-console, cordova-plugin-device, cordova-plugin-image-picker, cordova-plugin-splashscreen, cordova-plugin-statusbar, cordova-plugin-whitelist, crypto-js, dtrace-provider, fs-extra, gulp, gulp-install, gulp-jscs, gulp-jshint, gulp-load-plugins, gulp-rename, gulp-uglify, ionic-angular, ionic-plugin-deeplinks, ionic-plugin-keyboard, ionicons, js-yaml, jsonwebtoken, jwk-to-pem, mocha, node-rsa, request, rfr, rxjs, sw-toolbox, typescript, uuid, yargs, zone.js
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/src/services/spacefinder-sdk/index.ts, api/util/index.js, app/hooks/after_prepare/010_add_platform_class.js, app/src/app/app.component.ts

## Setup and usage

- Quickstart and Developer Guide: 1. The Quickstart guide walks through setting up a demo environment (5 minutes) with a tutorial of key app flows (30 minutes). This lab is self-contained and cleans up after itself by un-deploying all auto-generated AWS resources.
- Quickstart and Developer Guide: 2. For developers who want to dig deeper, we've also prepared a Developer Guide. The Developer Guide provides instructions on setting up the project pre-requisites manually in your developer environment.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-serverless-auth-reference-app/blob/master/README.md
- README SHA: a262e7934ee98ad47f2c562004a0b608641f47bb
- Manifests: Dockerfile, api/package.json, app/package.json, api/lambda/package.json, app/src/assets/vendor/bower_components/aws-sign-web/package.json
- Sampled source files: app/src/services/spacefinder-sdk/index.ts, api/util/index.js, app/hooks/after_prepare/010_add_platform_class.js, app/src/app/app.component.ts
- Git tree state: captured
- Evidence fingerprint: c38458d91e9bdd1fa706640970f827313cd4d1e75e7136bf4eedd80555e528bc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
