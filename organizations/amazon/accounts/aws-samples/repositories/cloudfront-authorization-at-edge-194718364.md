# aws-samples/cloudfront-authorization-at-edge

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/cloudfront-authorization-at-edge](https://github.com/aws-samples/cloudfront-authorization-at-edge)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/cloudfront-authorization-at-edge/blob/master/README.md)
- README blob SHA: 62c68916dbf4285fea22ffc3d33cbbab3f11085c
- README bytes captured: 22411
- README truncated at capture limit: False
- Repository ID: 194718364
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Protect downloads of your content hosted on CloudFront with Cognito authentication using cookies and Lambda@Edge

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:25:46+00:00

### Short excerpt (up to 300 words)

> This sample code is The sources that are The cookies that this

### README headings

- CloudFront authorization@edge
- TL;DR
- How to deploy
- Alternative: use HTTP headers
- Alternative: build an Auth@Edge solution yourself, using NPM library [cognito-at-edge](https://github.com/awslabs/cognito-at-edge)
- Repo contents
- Deploying the solution
- Option 1: Deploy through the Serverless Application Repository
- Option 2: Deploy by including the Serverless Application in your own CloudFormation template or CDK code
- Option 3: Deploy with SAM CLI
- Pre-requisites
- Deployment
- Option 4: Deploy as is, then test a custom application
- I already have a CloudFront distribution, I just want to add auth
- I already have an S3 bucket, I want to use that one
- I want to use another origin behind the CloudFront distribution
- I already have a Cognito User Pool, I want to reuse that one
- I want to use a social identity provider
- Deployment region
- SPA mode or Static Site mode?
- Deploying changes to the react-app or static-site
- Cookie compatibility
- Additional Cookies
- Accessing Lambda@Edge function logs
- Explanation
- Deleting the stack
- Contributing to this repo
- Declaration of npm dependencies
- License Summary

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: License Summary

> This sample code is

### Technology and requirements: Declaration of npm dependencies

> The sources that are

### Limitations and security: Cookie compatibility

> The cookies that this

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 107,015 |
| HTML | 2,699 |
| JavaScript | 1,978 |
| CSS | 1,900 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @tsconfig/node20, @types/adm-zip, @types/aws-lambda, @types/cookie, @types/fs-extra, @types/ncp, @types/node, adm-zip, aws-jwt-verify, aws-sdk, cookie, html-loader, ncp, prettier, s3-spa-upload, terser-webpack-plugin, ts-loader, typescript, webpack, webpack-bundle-analyzer
- src/cfn-custom-resources/client-secret-retrieval/package.json (capture: captured)
- src/cfn-custom-resources/fetch-jwks/package.json (capture: captured)
- src/cfn-custom-resources/generate-secret/package.json (capture: captured)
- src/cfn-custom-resources/lambda-code-update/package.json (capture: captured)
- src/cfn-custom-resources/react-app/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 535
- Forks at capture: 165
- Last updated: 2026-11-20T00:27:00Z
- Last pushed: 2026-11-15T23:53:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/cloudfront-authorization-at-edge)
- [README](https://github.com/aws-samples/cloudfront-authorization-at-edge/blob/master/README.md)
- [Issues](https://github.com/aws-samples/cloudfront-authorization-at-edge/issues)
- [Releases](https://github.com/aws-samples/cloudfront-authorization-at-edge/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
