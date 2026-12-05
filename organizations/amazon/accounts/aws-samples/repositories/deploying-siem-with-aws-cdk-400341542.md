# aws-samples/deploying-siem-with-aws-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/deploying-siem-with-aws-cdk](https://github.com/aws-samples/deploying-siem-with-aws-cdk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/deploying-siem-with-aws-cdk/blob/main/README.md)
- README blob SHA: ce10da911962b1b08ecf01184658348239c7f3e3
- README bytes captured: 8250
- README truncated at capture limit: False
- Repository ID: 400341542
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T23:07:16+00:00

### Short excerpt (up to 300 words)

> language : Korean

### README headings

- Deploying SIEM with AWS CDK
- Architecture
- Notices
- 1. Setting Up CDK Execution Environment
- 1.1. On Local
- 1.2. With EC2
- 2. Set environment variables
- 3. Create Lambda Deployment Packages
- 4. Set up CDK environment
- 5. CDK bootstrap
- 5-1. Update cdk.json
- 5-2. validate json
- 5-3. cdk bootstrap
- 6. CDK deploy
- 6-1. without GeoLite2
- 6-2. with GeoLite2 (optional)
- 6-3. with AllowedSourceIpAddresses in Elasticsearch Service (optional)
- 7. Update ES Access policy
- 8. Go to Kibana
- 9. Cleanup
- 10. Redeploy
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Deploying SIEM with AWS CDK

> language : Korean

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 144,615 |
| TypeScript | 32,494 |
| Shell | 3,911 |
| JavaScript | 269 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-ec2, @aws-cdk/aws-events, @aws-cdk/aws-events-targets, @aws-cdk/aws-iam, @aws-cdk/aws-kms, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-event-sources, @aws-cdk/aws-s3, @aws-cdk/aws-s3-notifications, @aws-cdk/aws-sns, @aws-cdk/aws-sns-subscriptions, @aws-cdk/aws-sqs, @aws-cdk/core, @aws-cdk/region-info, @types/jest, @types/node, aws-cdk, aws-sdk, jest
- lambda/deploy_es/requirements.txt (capture: captured) — dependency clues: crhelper, requests, requests-aws4auth, urllib3
- lambda/es_loader/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, botocore, elasticsearch, geoip2, python-dateutil, requests, requests-aws4auth, s3transfer, six, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 4
- Last updated: 2026-02-04T22:49:30Z
- Last pushed: 2023-10-03T04:46:12Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/deploying-siem-with-aws-cdk)
- [README](https://github.com/aws-samples/deploying-siem-with-aws-cdk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/deploying-siem-with-aws-cdk/issues)
- [Releases](https://github.com/aws-samples/deploying-siem-with-aws-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
