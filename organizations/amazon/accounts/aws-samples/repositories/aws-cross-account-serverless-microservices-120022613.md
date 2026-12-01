# aws-samples/aws-cross-account-serverless-microservices

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-cross-account-serverless-microservices](https://github.com/aws-samples/aws-cross-account-serverless-microservices)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-cross-account-serverless-microservices/blob/master/README.md)
- README blob SHA: 91b57899df3bffa3de3ce7aa6855fa470067ac6d
- README bytes captured: 12752
- README truncated at capture limit: False
- Repository ID: 120022613
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repo contains a sample application composed of a web application supported by two serverless microservices. The microservices will be owned by different product teams and deployed into different AWS accounts. At runtime, the microservices will communicate across accounts using an event-driven architecture.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T06:31:19+00:00

### Short excerpt (up to 300 words)

> This repo contains a sample application composed of a web application supported by two serverless microservices. The microservices will be owned by different product teams

### README headings

- AWS Cross Account Serverless Microservices
- License
- Deploying the serverless microservices sample application
- 1. Pre-requisites
- 2. Clone the sample Lambda function GitHub repository
- 3. Prepare the bootstrap script that will execute the CloudFormation templates and create the cross stack CodePipelines
- 4. Execute single-click-cross-account-pipeline.sh
- 5. Copy the microservice source code and push to AWS CodeCommit
- 6. Monitor deployment of the Booking microservice
- 7. Repeat steps 5 & 6 for the Airmiles microservice
- 8. Confirm the API endpoints for Booking & Airmiles
- 9. Create S3 Website web interface
- Cleanup
- Troubleshooting
- CLI version issue
- Useful references

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: AWS Cross Account Serverless Microservices

> This repo contains a sample application composed of a web application supported by two serverless microservices. The microservices will be owned by different product teams

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 21,981 |
| Python | 17,703 |
| JavaScript | 17,003 |
| Vue | 9,860 |
| CSS | 5,796 |
| HTML | 358 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Airmiles/requirements.txt (capture: captured)
- Booking/requirements.txt (capture: captured)
- Custom/requirements.txt (capture: captured) — dependency clues: boto3, requests
- WebUI/package.json (capture: captured) — dependency clues: autoprefixer, axios, babel-core, babel-loader, babel-plugin-transform-runtime, babel-preset-env, babel-preset-stage-2, babel-register, chalk, connect-history-api-fallback, copy-webpack-plugin, css-loader, cssnano, eventsource-polyfill, express, extract-text-webpack-plugin, file-loader, friendly-errors-webpack-plugin, html-webpack-plugin, http-proxy-middleware

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 36
- Forks at capture: 14
- Last updated: 2024-08-27T20:23:22Z
- Last pushed: 2023-11-10T12:51:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-cross-account-serverless-microservices)
- [README](https://github.com/aws-samples/aws-cross-account-serverless-microservices/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-cross-account-serverless-microservices/issues)
- [Releases](https://github.com/aws-samples/aws-cross-account-serverless-microservices/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
