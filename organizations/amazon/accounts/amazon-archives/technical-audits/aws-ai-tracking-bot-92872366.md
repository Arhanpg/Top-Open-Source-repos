# amazon-archives/aws-ai-tracking-bot

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-ai-tracking-bot
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:21:21+00:00

## Project purpose

A sample application that uses Lex, Polly, Cognito, and DynamobDB for a the implementation of a tracking application. A model described in a json file drives the creation of a Lex Bot using CloudFormation custom resources. This model can be extended, changed, replaced, reused easily driving the creation of a new tracking application with a web and android user interface. It is a model driven approach.

## Why this project is used

Code samples related to "Activity Tracking with a Voice-Enabled Bot on AWS" published on the AWS AI Blog

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, JavaScript, Vue, HTML, Python, Makefile, CSS, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: adm-zip, amazon-cognito-auth-js, autoprefixer, aws-lex-web-ui, aws-sdk, babel-core, babel-eslint, babel-loader, babel-plugin-istanbul, babel-plugin-transform-runtime, babel-preset-env, babel-preset-stage-2, babel-register, chai, chalk, chromedriver, connect-history-api-fallback, copy-webpack-plugin, cross-env, cross-spawn, css-loader, d3, eslint, eslint-config-airbnb-base, eslint-friendly-formatter, eslint-import-resolver-webpack, eslint-loader, eslint-plugin-html, eslint-plugin-import, eventsource-polyfill, express, extract-text-webpack-plugin, file-loader, friendly-errors-webpack-plugin, function-bind, html-webpack-plugin, http-proxy-middleware, inject-loader, json-loader, jsonschema, jsonwebtoken, karma, karma-coverage, karma-mocha, karma-phantomjs-launcher, karma-sourcemap-loader, karma-spec-reporter, karma-webpack, lolex, material-design-icons, minimist, mocha, moment, nightwatch, opn, optimize-css-assets-webpack-plugin, ora, phantomjs-prebuilt, radial-progress-chart, rimraf, roboto-fontface, selenium-server, semver, url-loader, uuid-js, v-tooltip, vue, vue-cookies, vue-loader, vue-router, vue-style-loader, vue-tables-2, vue-template-compiler, vueleton, vuetify, vuex, webpack, webpack-bundle-analyzer, webpack-dev-middleware, webpack-hot-middleware, webpack-merge
- Build/package tools: Gradle build file, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: TrackingBot-aws-my-sample-app-android/MySampleApp/app/src/main/java/com/mysampleapp/Application.java, dashboard-app/dashboard-app/config/index.js, dashboard-app/dashboard-app/src/bot-loader-vue.js, dashboard-app/dashboard-app/src/logger.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-ai-tracking-bot/blob/master/README.md
- README SHA: bc3a712ba5ef997564cbac017a4ea643c792f9d0
- Manifests: package.json, dashboard-app/Makefile, LexAppBuilder/package.json, dashboard-app/dashboard-app/package.json, LexAppBuilder/cfresources/package.json, TrackingBot-aws-my-sample-app-android/MySampleApp/build.gradle
- Sampled source files: TrackingBot-aws-my-sample-app-android/MySampleApp/app/src/main/java/com/mysampleapp/Application.java, dashboard-app/dashboard-app/config/index.js, dashboard-app/dashboard-app/src/bot-loader-vue.js, dashboard-app/dashboard-app/src/logger.js
- Git tree state: captured
- Evidence fingerprint: 886425899e4c882ff74d566bac21712c8c697790c44eba160566301a5f2c3b12

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
