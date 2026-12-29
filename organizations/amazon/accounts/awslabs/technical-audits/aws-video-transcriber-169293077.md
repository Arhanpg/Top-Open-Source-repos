# awslabs/aws-video-transcriber

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-video-transcriber
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T10:09:09+00:00

## Project purpose

This solution is built on AWS Lambda serverless architecture, the solution integrates services such as Amazon Transcribe to help customers complete video caption related operations on a web interface, for example, automatically generating video captions, proofreading and editing video captions, translating captions, and burning captions into videos.

## Why this project is used

This solution provides a serverless single page web application and set of supporting Amazon API Gateway end points and AWS Lambda functions which allow users to upload videos into S3 and compute and edit closed captions. AWS services used: Amazon S3, Amazon Elastic Transcoder, Amazon Transcribe, Amazon API Gateway, AWS Lambda and Amazon DynamoDB.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Handlebars, Shell, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @anttiviljami/serverless-stack-output, axios, bootstrap, datatables.net, datatables.net-bs4, debug, dropzone, file-saver, handlebars, jquery, parse-aws-s3-url, serverless-parameters, srt-parser-2, uuid, vanilla-router
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/web/js/app.js, deployment/build-s3-dist.sh, source/lambda/batchcomplete/batchcomplete.js, source/lambda/bootstrap/bootstrap.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-video-transcriber/blob/master/README.md
- README SHA: d52af9f8170eebd77f998acfe2f50dfa1a676fe2
- Manifests: source/web/package.json, source/lambda/createcaptions/package.json, source/lambda/customresource/package.json, source/lambda/extractaudio/package.json, source/lambda/putlanguage/package.json, source/lambda/reprocessvideo/package.json
- Sampled source files: source/web/js/app.js, deployment/build-s3-dist.sh, source/lambda/batchcomplete/batchcomplete.js, source/lambda/bootstrap/bootstrap.js
- Git tree state: captured
- Evidence fingerprint: 495382606a7144ba9d72921e7dd7575935bef12516f5eec00ec1019a43b8c629

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
