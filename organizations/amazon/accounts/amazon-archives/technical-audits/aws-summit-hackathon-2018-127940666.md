# amazon-archives/aws-summit-hackathon-2018

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-summit-hackathon-2018
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:26:47+00:00

## Project purpose

If you are new to Serverless or want a starting point for the AWS Summit hackathon, you can use this starter project to help you get going. This repo also includes sample data which you can use in your hotel booking app. This code contains a SAM template that defines the resources in your application, starter code for a Node.js Lambda function and some instructions to get you off the ground. Feel free to use this template to get started, though you are not required to use it. You are free to use other tools or libraries that you might be already familiar with.

## Why this project is used

Starter template and sample data for the 2018 AWS Summit hackathon

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-serverless-express, body-parser, express, pug
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.js, app.local.js, lambda.js

## Setup and usage

- Getting Started: Here are the instructions to start using the starter project:
- Getting Started: 1. Checkout the code: git clone day-one-space-tours
- Getting Started: 1. cd day-one-space-tours
- Getting Started: 1. You will need an Amazon S3 Bucket to be able to deploy the stack. Choose a bucket name and create a bucket first using the command aws s3 mb s3:// This bucket name must be globally unique.
- Getting Started: 1. Open package.json in an editor and replace the string in the package command script with the bucket name you choose in previous step
- Getting Started: 1. Now you are ready to get started with development. Use npm install to install required modules and start coding!

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-summit-hackathon-2018/blob/master/README.md
- README SHA: 390e680e08ec858c7528ac53492977e73e366368
- Manifests: package.json
- Sampled source files: app.js, app.local.js, lambda.js
- Git tree state: captured
- Evidence fingerprint: 9b648cc9e2488c2f593683ee3895a3218a59c1e9692daa97acb9be29c6d0745e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
