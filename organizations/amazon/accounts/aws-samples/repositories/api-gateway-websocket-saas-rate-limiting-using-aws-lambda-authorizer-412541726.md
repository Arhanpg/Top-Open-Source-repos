# aws-samples/api-gateway-websocket-saas-rate-limiting-using-aws-lambda-authorizer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/api-gateway-websocket-saas-rate-limiting-using-aws-lambda-authorizer](https://github.com/aws-samples/api-gateway-websocket-saas-rate-limiting-using-aws-lambda-authorizer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/api-gateway-websocket-saas-rate-limiting-using-aws-lambda-authorizer/blob/main/README.md)
- README blob SHA: 105c25d30cb7b7663c131ff2dbf95f89d3054b0b
- README bytes captured: 10789
- README truncated at capture limit: False
- Repository ID: 412541726
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

When creating a SaaS multi-tenant systems which require websocket connections we need a way to rate limit those connections on a per tenant basis. With Amazon API Gateway you have the option to use usage plans with HTTP connections however they are not available for websockets. To enable rate limiting we can use a API Gateway Lambda Authorizer to validate a connection and control access. Using a Lambda Authorizer we can implement code to allow the system to valid connection rates and throttle inbound connections on a per tenant basis. This sample also demonstrates pool and silo modes for handling the message traffic per tenant.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T19:56:08+00:00

### Short excerpt (up to 300 words)

> 1. The client sends 1. <a href="https://maven.apache.org/">Apache Maven</a> See CONTRIBUTING for more

### README headings

- API Gateway WebSocket SaaS Multi-Tenant Rate Limiting
- Architecture
- Requirements
- Setup
- Sample Web Page
- Cleanup
- Silo vs Pooled Message processing
- Silo
- Pooled
- DynamoDB Table Structures
- Tenant Table
- Limit Table
- Session Table
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> 1. The client sends

### Technology and requirements: Requirements

> 1. <a href="https://maven.apache.org/">Apache Maven</a>

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 29,602 |
| Java | 28,793 |
| HTML | 1,758 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: api-gateway-websocket-saas-rate-limiting-using-aws-lambda-authorizer-cdk, apigatewayv2-alpha, apigatewayv2-integrations-alpha, aws-cdk-lib, constructs, exec-maven-plugin, hamcrest-core, junit, maven-compiler-plugin
- lambda/package.json (capture: captured) — dependency clues: @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-dynamodb, @aws-sdk/client-sts, @aws-sdk/credential-providers, @aws-sdk/lib-dynamodb

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 36
- Forks at capture: 4
- Last updated: 2026-04-30T15:13:24Z
- Last pushed: 2026-04-30T15:13:15Z
- Topics: api-gateway, multitenancy, multitenant, saas, throttle, throttling, websocket, websockets

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/api-gateway-websocket-saas-rate-limiting-using-aws-lambda-authorizer)
- [README](https://github.com/aws-samples/api-gateway-websocket-saas-rate-limiting-using-aws-lambda-authorizer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/api-gateway-websocket-saas-rate-limiting-using-aws-lambda-authorizer/issues)
- [Releases](https://github.com/aws-samples/api-gateway-websocket-saas-rate-limiting-using-aws-lambda-authorizer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
