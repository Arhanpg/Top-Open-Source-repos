# amazon-archives/aws-sagemaker-guard

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-sagemaker-guard
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T09:49:10+00:00

## Project purpose

> AWS-SageMaker-Guard: Amazon SageMaker notebook instance management at scale using Amazon Cognito, Amazon Cloud Directory, and AWS Systems Manager

## Why this project is used

This repository hosts a project that allows oragnizations to manage a fleet of sagemaker notebook instances using Cognito and CloudDirectory.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Vue, Shell, HTML, CSS, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: ajv, amazon-cognito-identity-js, amazon-cognito-js, async-mutex, aws-lex-web-ui, aws-sdk, aws4, axios, babel-core, babel-loader, babel-plugin-lodash, babel-plugin-transform-runtime, babel-preset-env, babel-preset-es2015, babel-preset-stage-2, bluebird, body-parser, bundle-loader, cfn-lambda, cfn-response, chalk, chromedriver, clean-deep, compression-webpack-plugin, cross-env, crypto-js, css-loader, csvtojson, deepcopy, exports-loader, express, extract-text-webpack-plugin, faker, favicons-webpack-plugin, file-loader, generate-password, handlebars, html-webpack-plugin, http-link-header, idle-js, idle-vue, install, jq-cli-wrapper, json-pointer-rfc6901, json-schema-ref-parser, json-stringify-pretty-compact, jsonlint, jsonschema, jsonwebtoken, jszip, jwk-to-pem, lodash, lodash-webpack-plugin, memoizee, merge-json-schemas, mime-types, morgan, multer, nightwatch, node-jose, node-sass, nodeunit, normalize.css, npm, ora, path, pretty-bytes, progress-bar-webpack-plugin, pug, query-string, querystring-browser, quick-lru, recursive-readdir-synchronous, sass-loader, selenium-server, style-loader, transform-runtime, uglify-es, uglify-es-webpack-plugin, uglifyjs-webpack-plugin, url, url-template, v-tooltip, velocity, velocityjs, vmd, vue, vue-async-computed, vue-json-schema, vue-loader, vue-material, vue-particles, vue-router, vue-template-compiler, vuex, vuex-cognito-sync, vuex-router-sync, webpack, webpack-archive-plugin, webpack-bundle-analyzer, webpack-dev-server, webpack-merge, webpack-s3-plugin
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/util/nodejs/lib/list_apis/index.js, website/app/index.js, website/app/store/api/actions/index.js, website/app/store/api/index.js

## Setup and usage

- Getting Started: First, install all prerequisites:
- Getting Started: cp config.json.example config.json
- Getting Started: Next, use the following command to launch a CloudFormation template to create the S3 bucket to be used for lambda code and CloudFormation templates. Wait for this template to complete (you can watch progress from the AWS CloudFormation console)
- Getting Started: npm run stack dev/bootstrap up
- Getting Started: Now edit config.json with you information.
- Getting Started: | param | description |
- Getting Started: |-------|-------------|
- Getting Started: |region | the AWS region to launch stacks in |

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-sagemaker-guard/blob/master/README.md
- README SHA: 257b5a3631454cd7f679306053145b63739738fd
- Manifests: Makefile, package.json, lambda/Makefile, website/Makefile, lambda/util/Makefile, lambda/util/nodejs/package.json
- Sampled source files: lambda/util/nodejs/lib/list_apis/index.js, website/app/index.js, website/app/store/api/actions/index.js, website/app/store/api/index.js
- Git tree state: captured
- Evidence fingerprint: 2029c48c2585cc2e6e11f8ade71c406799bb28d1eeb486ffb6228bee30e76bd6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
