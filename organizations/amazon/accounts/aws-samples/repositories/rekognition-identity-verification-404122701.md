# aws-samples/rekognition-identity-verification

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/rekognition-identity-verification](https://github.com/aws-samples/rekognition-identity-verification)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/rekognition-identity-verification/blob/main/README.md)
- README blob SHA: 0029de93ca6493c9483b2eb842190bd5fc7332c8
- README bytes captured: 7845
- README truncated at capture limit: False
- Repository ID: 404122701
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Example implementation of the Identity Verification using Amazon Rekognition whitepaper.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:51:53+00:00

### Short excerpt (up to 300 words)

> export RIV_STACK_NAME=Riv-Prod There are two personas

### README headings

- Amazon Rekognition Identity Verification (RIV)
- Prerequisites
- Setup the AWS CLI
- Launch the Windows-specific script
- Launch the Linux-specific script
- Solution Deployment
- Run the script
- Create a bucket in your desired region.
- If the specified bucket does not exist, it will be created.
- Note: Bucket name cannot contain dots (.)
- Customers can deploy multiple instances to the same region (Prod vs Dev)
- If this value is not set then it defaults to 'Riv-Prod'
- You control this functionality by setting the Landing Zone Name value
- Running this command will install any dependencies (brew, yum, or apt required)
- After preparing the local machine it will synthesize and deploy into your environment.
- How do I run the amplify app locally
- How is the code organized
- How do I get intellisence in Microsoft Visual Studio Code

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: You control this functionality by setting the Landing Zone Name value

> export RIV_STACK_NAME=Riv-Prod

### Technology and requirements: Prerequisites

> There are two personas

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 197,197 |
| JavaScript | 83,211 |
| Dockerfile | 13,179 |
| Shell | 8,943 |
| HTML | 1,870 |
| CSS | 930 |
| Batchfile | 922 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- images/cdk-deploy/Dockerfile (capture: captured)
- images/cdk-deploy/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws_cdk.aws_amplify_alpha, boto3, constructs, setuptools, virtualenv
- src/frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws-amplify/ui-react-liveness, @awsui/components-react, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, aws-amplify, react, react-dom, react-icons, react-json-tree, react-responsive-modal, react-router-dom, react-scripts, react-youtube, use-awsui, use-awsui-router, web-vitals
- src/shared/requirements.txt (capture: captured) — dependency clues: aws_xray_sdk, boto3
- src/test-client/requirements.txt (capture: captured) — dependency clues: boto3, click, names, pygments, requests, wheel
- src/bulk-loader/batch-handler/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 48
- Forks at capture: 41
- Last updated: 2026-09-18T18:10:15Z
- Last pushed: 2023-09-21T16:30:51Z
- Topics: aws, rekognition

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/rekognition-identity-verification)
- [README](https://github.com/aws-samples/rekognition-identity-verification/blob/main/README.md)
- [Issues](https://github.com/aws-samples/rekognition-identity-verification/issues)
- [Releases](https://github.com/aws-samples/rekognition-identity-verification/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
