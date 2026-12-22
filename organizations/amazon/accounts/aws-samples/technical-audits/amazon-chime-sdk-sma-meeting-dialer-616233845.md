# aws-samples/amazon-chime-sdk-sma-meeting-dialer

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-chime-sdk-sma-meeting-dialer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:40:48+00:00

## Project purpose

This demo combines several different components to produce an application that will create a multi-mode Amazon Chime SDK Meeting. Participants can be created either by uploading a file to an Amazon Simple Storage Service (S3) bucket or through a web page. The participants of this meeting will be sent an email with meeting details and optionally called directly. Participants to this meeting have the option of joining by phone or by WebRTC client.

## Why this project is used

This demo combines several different components to produce an application that will create a multi-mode Amazon Chime SDK Meeting. Participants can be created either by uploading a file to an Amazon Simple Storage Service (S3) bucket or through a web page. The participants of this meeting will be sent an email with meeting details and optionally called directly. Participants to this meeting have the option of joining by phone or by WebRTC client.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, JavaScript, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/ui-react, @babel/core, @babel/preset-env, @babel/preset-react, @cloudscape-design/components, @cloudscape-design/global-styles, @types/aws-lambda, @types/fs-extra, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, amazon-chime-sdk-component-library-react, amazon-chime-sdk-js, aws-amplify, aws-cdk, aws-cdk-lib, axios, babel-loader, boto3, botocore, cdk-amazon-chime-resources, constructs, css-loader, esbuild, eslint, eslint-import-resolver-typescript, eslint-plugin-import, file-loader, fs-extra, html-loader, html-webpack-plugin, jmespath, projen, protobufjs, python-dateutil, react, react-dom, react-router-dom, regenerator-runtime, s3transfer, six, style-loader, styled-components, styled-system, ts-node, typescript, urllib3, webpack, webpack-cli, webpack-dev-server
- Build/package tools: npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: site/src/App.js, site/src/index.js, src/index.ts, site/src/Config.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-chime-sdk-sma-meeting-dialer/blob/main/README.md
- README SHA: d13d5e77f6a4b418b55b4a5935cd2fc061d1329a
- Manifests: package.json, site/package.json, src/resources/createMeeting/pyproject.toml, src/resources/createMeeting/requirements.txt, src/resources/endMeeting/pyproject.toml, src/resources/endMeeting/requirements.txt
- Sampled source files: site/src/App.js, site/src/index.js, src/index.ts, site/src/Config.js
- Git tree state: captured
- Evidence fingerprint: 622b165c3463c813013411bee337129ff01921e4f19fb2d9f63e502e7fa49094

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
