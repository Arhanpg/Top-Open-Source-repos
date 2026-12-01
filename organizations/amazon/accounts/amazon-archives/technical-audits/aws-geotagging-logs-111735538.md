# amazon-archives/aws-geotagging-logs

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-geotagging-logs
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:21:35+00:00

## Project purpose

> Enrich log files with geo-location information and analyze using AWS Athena and/or ElasticSearch

## Why this project is used

Enriches AWS logs with geo-location information and uses Elasticsearch and AWS Athena to analyze.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, Makefile, Harbour
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk, aws4, axios, basic-auth-connect, bluebird, body-parser, cfn-lambda, chalk, compress, compression, express, express-basic-auth, express-http-proxy, forever, generate-password, handlebars, http-proxy, json-stringify-pretty-compact, morgan, nodeunit, optimist, p-retry, parse-json, pem, progress-bar, range, recursive-readdir, require-dir-all, stack-utils, ttl
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/cfn-es/lib/index.js, lambda/cfn-es/lib/mappings/index.js, lambda/cfn-kibana/lib/index.js, lambda/cfn-ZoneName/lib/index.js

## Setup and usage

- Getting Started: First, install all prerequisites:
- Getting Started: Next, use the following command to launch a CloudFormation template to create the S3 bucket to be used for Lambda code and CloudFormation templates. Wait for this template to complete (you can watch progress from the AWS CloudFormation console)
- Getting Started: npm run stack dev/bootstrap up
- Getting Started: After the template has launched, use the following command to build all assets and upload to the S3 bucket created in the previous step:
- Getting Started: Finally, run the following command to get the url to launch your template.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-geotagging-logs/blob/master/README.md
- README SHA: c292046e43ac6354b5b4e46dbc7988f64ede80f5
- Manifests: Makefile, package.json, proxy/package.json, lambda/cfn-athena/Makefile, lambda/cfn-athena/package.json, lambda/cfn-es/Makefile
- Sampled source files: lambda/cfn-es/lib/index.js, lambda/cfn-es/lib/mappings/index.js, lambda/cfn-kibana/lib/index.js, lambda/cfn-ZoneName/lib/index.js
- Git tree state: captured
- Evidence fingerprint: 58cfdc8fd085beb16f4e7deded1971caecba43425ebbdd96130616c5f9248c24

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
