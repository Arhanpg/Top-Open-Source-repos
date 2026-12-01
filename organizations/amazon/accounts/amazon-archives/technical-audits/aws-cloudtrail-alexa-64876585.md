# amazon-archives/aws-cloudtrail-alexa

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-cloudtrail-alexa
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:02:38+00:00

## Project purpose

**How does the Alexa integration with AWS CloudTrail work?**

## Why this project is used

This allows AWS CloudTrail customers to make CloudTrail lookup requests using an Amazon Alexa enabled device.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: babel-cli, babel-core, babel-plugin-add-module-exports, babel-plugin-transform-es2015-modules-commonjs, babel-preset-es2015, babelify, benchmark, bluebird, chai, coveralls, es6-promise, eslint, fs-extra, jscs-jsdoc, karma, karma-browserify, karma-firefox-launcher, karma-mocha, karma-mocha-reporter, lodash, lodash-es, mocha, native-promise-only, nyc, recursive-readdir, rimraf, rollup, rollup-plugin-node-resolve, rollup-plugin-npm, rsvp, semver, uglify-js, yargs
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Lambda Files/async/lib/index.js, Lambda Files/async/index.js, Lambda Files/index.js, Lambda Files/async/lib/apply.js

## Setup and usage

- Getting Started: **Option One** – If your CloudTrail trails and Lambda function belong to the same AWS account, follow step one. In step one, use the AWS CloudFormation template to create the IAM role and Lambda function. You can skip steps two and three.
- Getting Started: **Option Two** – If your CloudTrail trails and Lambda function belong to separate AWS accounts, skip step one. In steps two and three, you manually create the IAM role and Lambda function.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-cloudtrail-alexa/blob/master/README.md
- README SHA: b90bf0aa83fceb0e8928f7342a2aa9eb1071f5e0
- Manifests: Lambda Files/async/Makefile, Lambda Files/async/package.json
- Sampled source files: Lambda Files/async/lib/index.js, Lambda Files/async/index.js, Lambda Files/index.js, Lambda Files/async/lib/apply.js
- Git tree state: captured
- Evidence fingerprint: 97610886c3c10f75631a32661ae9f063ea76a4cb63eab5b0333608b30bed32ef

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
