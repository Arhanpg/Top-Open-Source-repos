# aws-samples/aws-iam-temporary-elevated-access-broker

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-iam-temporary-elevated-access-broker](https://github.com/aws-samples/aws-iam-temporary-elevated-access-broker)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-iam-temporary-elevated-access-broker/blob/main/README.md)
- README blob SHA: f764cc8a114485abd774a6bbff8a76fbcf91fbb2
- README bytes captured: 53019
- README truncated at capture limit: False
- Repository ID: 412216020
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Allow users to request temporary elevated access to your AWS environment

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T17:11:15+00:00

### Short excerpt (up to 300 words)

> The solution comprises a In designing this temporary Due to restrictions on The temporary elevated access

### README headings

- A minimal reference implementation for temporary elevated access
- Contents
- Deploying the solution
- Solution overview
- Using the broker alongside your existing access solution
- **Prerequisites**
- **Dependencies**
- **Development environment setup**
- **Packaging artifacts**
- **Deploying the broker**
- Integrating with your identity provider
- Creating authorization groups
- Adding a Groups claim to ID tokens
- **Creating target roles**
- Building the app UI
- Enabling CORS
- Using the solution
- Basic navigation
- Submitting requests
- Request status values
- Extending the solution
- Customizing the UI
- Keeping network traffic within your private network
- Changing the evaluation process
- Changing the authorization model
- Using session policies to reduce the scope of permissions
- Using a different identity provider
- Using SAML 2.0 instead of OpenID Connect
- Displaying AWS account aliases ("friendly names") instead of IDs
- Data plane access

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution overview

> The solution comprises a

### Architecture and design: Design principles

> In designing this temporary

### Technology and requirements: **Prerequisites**

> Due to restrictions on

### Limitations and security: Security considerations

> The temporary elevated access

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 70,353 |
| Python | 44,495 |
| JavaScript | 3,948 |
| CSS | 3,583 |
| HTML | 2,084 |
| Shell | 81 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- okta-authorizer/package.json (capture: captured) — dependency clues: @okta/jwt-verifier, jwt-decode
- ui-frontend/package.json (capture: captured) — dependency clues: @okta/okta-react, @types/react-dom, @types/react-router-dom, aws-northstar, connected-react-router, react, react-dom, react-redux, react-router-dom, react-scripts, typescript
- lambda-layer/python/requirements.txt (capture: captured) — dependency clues: PyJWT, aws-xray-sdk, boto3, botocore, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 133
- Forks at capture: 34
- Last updated: 2026-10-06T05:14:51Z
- Last pushed: 2023-11-07T17:03:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-iam-temporary-elevated-access-broker)
- [README](https://github.com/aws-samples/aws-iam-temporary-elevated-access-broker/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-iam-temporary-elevated-access-broker/issues)
- [Releases](https://github.com/aws-samples/aws-iam-temporary-elevated-access-broker/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
