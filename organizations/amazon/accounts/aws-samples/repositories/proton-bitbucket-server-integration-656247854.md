# aws-samples/proton-bitbucket-server-integration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/proton-bitbucket-server-integration](https://github.com/aws-samples/proton-bitbucket-server-integration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/proton-bitbucket-server-integration/blob/main/README.md)
- README blob SHA: 28c763f87d953c49e18ff99eea15596edb0961ea
- README bytes captured: 7919
- README truncated at capture limit: False
- Repository ID: 656247854
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:45:53+00:00

### Short excerpt (up to 300 words)

> The figure below shows cd synccode/ npm install Before starting the solution

### README headings

- Proton Integration with Bitbucket Server
- Overview
- Requirements
- Setup
- Create a personal token on the Bitbucket server
- Launch a CloudFormation stack
- Clone the Git repository containing the solution source code
- Install the NodeJS packages with npm
- Install the NodeJS packages with npm for ProtonSvcS3ProcessorCode and ProtonEnvS3ProcessorCode lambda functions.
- Prepare the packages for deployment, first update the "./infra/infra.yaml" file and update ProtonSvcS3ProcessorCode and ProtonEnvS3ProcessorCode bucket/key name,Then run:
- Edit the CloudFormation  parameters file
- Create the CloudFormation stack
- Create a webhook on the Bitbucket Server
- Conclusion

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The figure below shows

### Getting started and usage: Install the NodeJS packages with npm

> cd synccode/ npm install

### Technology and requirements: Requirements

> Before starting the solution

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 26,471 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- ProtonEnvS3ProcessorCode/package.json (capture: captured) — dependency clues: aws-sdk, diff, tar-fs, zlib
- ProtonSvcS3ProcessorCode/package.json (capture: captured) — dependency clues: aws-sdk, diff, tar-fs, zlib
- synccode/package.json (capture: captured) — dependency clues: axios
- ProtonEnvS3ProcessorCode/dependencies/nodejs/package.json (capture: captured) — dependency clues: aws-sdk, diff, tar-fs, zlib
- ProtonSvcS3ProcessorCode/dependencies/nodejs/package.json (capture: captured) — dependency clues: aws-sdk, diff, tar-fs, zlib

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-02-04T23:03:14Z
- Last pushed: 2023-11-10T20:56:42Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/proton-bitbucket-server-integration)
- [README](https://github.com/aws-samples/proton-bitbucket-server-integration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/proton-bitbucket-server-integration/issues)
- [Releases](https://github.com/aws-samples/proton-bitbucket-server-integration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
