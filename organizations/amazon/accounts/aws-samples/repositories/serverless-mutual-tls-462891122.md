# aws-samples/serverless-mutual-tls

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/serverless-mutual-tls](https://github.com/aws-samples/serverless-mutual-tls)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/serverless-mutual-tls/blob/main/README.md)
- README blob SHA: e5123e3104f8a32aa270da32a4020623628c78a4
- README bytes captured: 20969
- README truncated at capture limit: False
- Repository ID: 462891122
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T09:55:39+00:00

### Short excerpt (up to 300 words)

> mTLS refers to two To run the sample In addition to above

### README headings

- Mutual TLS for Java based AWS Lambda functions
- Overall Architecture
- What is the need of mutual TLS in serverless?
- Understanding KeyStore and TrustStore in Java
- Overview
- Provide client certificate in Lambda function artifact
- Provide client certificate in Lambda layer
- Store passwords securely in AWS Systems Manager Parameter Store
- Provide multiple client certificates in Lambda layers
- Setup
- Prerequisites
- Build and Deploy
- Verification
- Additional Security
- Cleanup
- Conclusion
- Appendix
- Contributors
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is the need of mutual TLS in serverless?

> mTLS refers to two

### Technology and requirements: Prerequisites

> To run the sample

### Limitations and security: Additional Security

> In addition to above

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 32,546 |
| Shell | 11,986 |
| Dockerfile | 180 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/pom.xml (capture: captured) — dependency clues: apigatewayv2-alpha, apigatewayv2-integrations-alpha, aws-cdk-lib, constructs, exec-maven-plugin, infrastructure, maven-compiler-plugin
- software/pom.xml (capture: captured) — dependency clues: aws-lambda-java-core, aws-lambda-java-events, software
- software/0-lambda-no-mtls/pom.xml (capture: captured) — dependency clues: aws-lambda-java-core, aws-lambda-java-events, lambda-no-mtls, maven-shade-plugin, software
- software/1-lambda-only/pom.xml (capture: captured) — dependency clues: aws-lambda-java-core, aws-lambda-java-events, lambda-only, maven-shade-plugin, software
- software/2-lambda-using-separate-layer/pom.xml (capture: captured) — dependency clues: aws-lambda-java-core, aws-lambda-java-events, lambda-using-separate-layer, maven-shade-plugin, software
- software/3-lambda-using-parameter-store/pom.xml (capture: captured) — dependency clues: aws-lambda-java-core, aws-lambda-java-events, lambda-using-parameter-store, maven-shade-plugin, powertools-parameters, software

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 21
- Forks at capture: 9
- Last updated: 2026-05-03T09:22:26Z
- Last pushed: 2022-03-05T22:07:24Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/serverless-mutual-tls)
- [README](https://github.com/aws-samples/serverless-mutual-tls/blob/main/README.md)
- [Issues](https://github.com/aws-samples/serverless-mutual-tls/issues)
- [Releases](https://github.com/aws-samples/serverless-mutual-tls/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
