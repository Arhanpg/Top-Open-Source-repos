# aws-samples/redcap-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/redcap-on-aws](https://github.com/aws-samples/redcap-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/redcap-on-aws/blob/main/README.md)
- README blob SHA: 1fffb73832f3f3a3f927c457cf4c87effdc4ea24
- README bytes captured: 40608
- README truncated at capture limit: False
- Repository ID: 743340409
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deploy REDCap (https://www.project-redcap.org/) on AWS with serverless resources

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:30:41+00:00

### Short excerpt (up to 300 words)

> yarn install The following, is a You need to install 1. **AWS WAF**: Firewall

### README headings

- REDCap deployment on AWS with serverless services
- Architecture
- Main features
- 1. Security
- 2. Serverless
- 3. IaC using AWS CDK
- 4. Disaster recovery
- How to deploy
- 1. Prerequisites
- 2. Install Node.js dependencies
- 3. Configure your stage in stages.ts file
- 3.1 Pre-configured stages
- 3.2 Stage configuration
- 4. Configure basic REDCap settings
- 5. Domain configuration
- 5.1 Use a registered domain in your AWS account in Amazon Route 53
- 5.1.1 Use redcap as subdomain
- 5.1.2 Without a subdomain
- 5.2 Use a registered domain in an external AWS account
- 5.2.1 Use redcap as subdomain
- 5.2.2 Without a subdomain
- 5.3 External DNS provider
- 5.3.1 Use redcap as subdomain
- 5.3.2 Without a subdomain
- 5.4 If you do not own a registered domain
- 6. Deploy the project
- 7. Amazon Simple Email Service (SES) - production mode
- 8. Database scale down and disabling the cron scheduler
- Updating REDCap versions
- 1. Update stages.ts file

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 2. Install Node.js dependencies

> yarn install

### Architecture and design: Architecture

> The following, is a

### Technology and requirements: 1. Prerequisites

> You need to install

### Limitations and security: 1. Security

> 1. **AWS WAF**: Firewall

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 157,733 |
| Shell | 16,018 |
| JavaScript | 4,886 |
| Dockerfile | 3,946 |
| EJS | 1,965 |
| Python | 606 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/aws-apprunner-alpha, @biomejs/biome, @tsconfig/node22, @types/lodash, @types/node, aws-cdk-lib, cdk-nag, constructs, csv-parse, globals, hygen, moment, node-gyp, sst, typescript
- containers/redcap-docker-apache/Dockerfile (capture: captured)
- packages/functions/package.json (capture: captured) — dependency clues: @aws-sdk/client-codebuild, @aws-sdk/client-iam, @aws-sdk/client-secrets-manager, @aws-sdk/client-sfn, @types/aws-lambda, @types/node, deasync, sst
- tests/loadtest/locust/requirements.txt (capture: captured) — dependency clues: locust

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 17
- Forks at capture: 6
- Last updated: 2026-10-22T01:29:56Z
- Last pushed: 2026-10-22T01:30:44Z
- Topics: cdk, redcap, serverless, sst

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/redcap-on-aws)
- [README](https://github.com/aws-samples/redcap-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/redcap-on-aws/issues)
- [Releases](https://github.com/aws-samples/redcap-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
