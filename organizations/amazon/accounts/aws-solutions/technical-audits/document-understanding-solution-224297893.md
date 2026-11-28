# aws-solutions/document-understanding-solution

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/document-understanding-solution
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:12:17+00:00

## Project purpose

As of 09/14/2023, Document Understanding Solution has been deprecated and will not be receiving any additional features or updates. We encourage customers to explore the new solution: https://aws.amazon.com/solutions/implementations/enhanced-document-understanding-on-aws/.

## Why this project is used

Example of integrating & using Amazon Textract, Amazon Comprehend, Amazon Comprehend Medical, Amazon Kendra to automate the processing of documents for use cases such as enterprise search and discovery, control and compliance, and general business process workflow.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Python, TypeScript, SCSS, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-apigateway, @aws-cdk/aws-cloudformation, @aws-cdk/aws-cognito, @aws-cdk/aws-dynamodb, @aws-cdk/aws-ec2, @aws-cdk/aws-elasticsearch, @aws-cdk/aws-events, @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-event-sources, @aws-cdk/aws-logs, @aws-cdk/aws-s3, @aws-cdk/aws-s3-deployment, @aws-cdk/aws-s3-notifications, @aws-cdk/aws-sns, @aws-cdk/aws-sqs, @aws-cdk/core, @babel/helper-validator-identifier, @types/node, adm-zip, autoprefixer, aws-amplify, aws-cdk, aws-sdk, aws-sdk-mock, babel-eslint, boto3, botocore, certifi, chai, chardet, classnames, date-fns, docutils, dotenv, elasticsearch, eslint, eslint-config-prettier, eslint-plugin-import, eslint-plugin-prettier, eslint-plugin-react, eslint-plugin-react-hooks, express, filetype, idna, inquirer, jmespath, legally, lodash, logger, minimist, mocha, next, next-redux-wrapper, node-fetch, normalizr, npm-run-all, prettier, proxyquire, python_dateutil, query-string, ramda, react, react-dom, react-dropzone, react-highlighter, react-intersection-observer, react-joyride, react-pdf, react-redux, react-webcam, readline-sync, redux, redux-actions, redux-devtools-extension, redux-promise, redux-thunk, requests, requests-aws4auth, s3transfer, sass, serialize-javascript, short-uuid, sinon, sinon-chai, six, susy, typescript, urllib3
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/app/pages/documents/index.js, source/app/pages/index.js, source/app/pages/styleguide/index.js, deployment/document-understanding-cicd/index.js

## Setup and usage

- Getting Started with CICD Deploy: - Create a bucket to act as the target Amazon S3 distribution bucket
- Getting Started with CICD Deploy: _Note:_ You will have to create an S3 bucket with the template 'my-bucket-name- '; aws_region is where you are testing the customized solution.
- Getting Started with CICD Deploy: For example, you create a bucket called my-solutions-bucket-us-east-1,
- Getting Started with CICD Deploy: - Now build the distributable:
- Getting Started with CICD Deploy: chmod +x ./deployment/build-s3-dist.sh
- Getting Started with CICD Deploy: ./deployment/build-s3-dist.sh
- Getting Started with CICD Deploy: ./deployment/build-s3-dist.sh my-solutions-bucket document-understanding-solution v1.0.0
- Getting Started with CICD Deploy: - Deploy the distributable to an Amazon S3 bucket in your account. _Note:_ you must have the AWS Command Line Interface installed.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/document-understanding-solution/blob/main/README.md
- README SHA: 6161b1c737e9c0b7d8970d25bcd9ead21da3dbfa
- Manifests: source/package.json, deployment/document-understanding-cicd/package.json, deployment/logger/package.json, source/lambda/boto3/requirements.txt, source/lambda/elasticsearch/requirements.txt
- Sampled source files: source/app/pages/documents/index.js, source/app/pages/index.js, source/app/pages/styleguide/index.js, deployment/document-understanding-cicd/index.js
- Git tree state: captured
- Evidence fingerprint: a2a5512837ea38246134ef90438e6c549e00925eb81b5818d356a89960670b58

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
