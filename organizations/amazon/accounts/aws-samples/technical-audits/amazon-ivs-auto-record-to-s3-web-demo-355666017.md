# aws-samples/amazon-ivs-auto-record-to-s3-web-demo

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ivs-auto-record-to-s3-web-demo
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:42:00+00:00

## Project purpose

This demo web application is an educational tool to show how to use the **Auto-record to S3** feature of Amazon IVS to automatically record livestreams, and make them available for on-demand viewing.

## Why this project is used

This repository contains a basic livestream to video on-demand web application. The app is built on Amazon IVS and uses the Auto-record to S3 feature to automatically record streams. Recorded streams are played back using the Amazon IVS Player SDK.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, lodash.isempty, react, react-dom, react-router-dom, react-scripts, web-vitals
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: web-ui/src/App.js, web-ui/src/index.js, serverless/lambda/index.js, web-ui/src/App.test.js

## Setup and usage

- Getting Started: **\*IMPORTANT NOTE:** Deploying this demo application in your AWS account will create and consume AWS resources, which will cost money.\*
- Getting Started: To successfully complete the installation, you will need the following information and resources:
- Getting Started: **AWS Account and Access**
- Getting Started: If you don't have an AWS account yet, here's the process for creating one.
- Getting Started: AWS uses the Identity and Access Management service to give roles and privileges to users. For your reference, here's AWS guidance on using the IAM service.
- Getting Started: The IAM user used to install the IVS R2S3 software will need sufficient permissions to create and manage the following:
- Getting Started: * CloudFormation Stacks
- Getting Started: **Other Information and Resources**

## Limitations and caveats

- Known Issues: * The Amazon IVS channel used in this demo must be named IVS-Channel.
- Known Issues: * Because of the distributed nature of Amazon CloudFront, you may get 403 or 404 errors if you try to use this application before CloudFront has completed its propagation to all EDGE locations. This may take up to a few hours.
- Known Issues: * The application was written for demonstration purposes and not for production use.
- Known Issues: * Currently only tested in the us-west-2 (Oregon) region. Additional regions may be supported depending on service availability.
- Known Issues: * Thumbnail selection in the admin panel is not working as expected.
- Known Issues: * Deleting a vod in the UI does not delete the corresponding m3u8 playlist files or thumbnails in the S3 bucket. To remove files, follow the instructions in the Serverless README.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ivs-auto-record-to-s3-web-demo/blob/main/README.md
- README SHA: 9892d6fd2010c336a8965820511eb9de9f8f1021
- Manifests: web-ui/package.json
- Sampled source files: web-ui/src/App.js, web-ui/src/index.js, serverless/lambda/index.js, web-ui/src/App.test.js
- Git tree state: captured
- Evidence fingerprint: eb5d1eeb7093fe9279ea65f57d573c3d433e05877a65e5b2774edbf3efbf7775

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
