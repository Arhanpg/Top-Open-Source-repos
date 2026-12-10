# aws-samples/sample-player-gateway-for-live-games-with-cloudfront

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-player-gateway-for-live-games-with-cloudfront](https://github.com/aws-samples/sample-player-gateway-for-live-games-with-cloudfront)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-player-gateway-for-live-games-with-cloudfront/blob/main/README.md)
- README blob SHA: ed01d20428bdf40f0dd2607c792f4e75c5ef49ab
- README bytes captured: 9444
- README truncated at capture limit: False
- Repository ID: 1252774313
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

CDK blueprint for edge security and DDoS protection on gaming player gateways using CloudFront, WAF (with JA4 TLS fingerprinting), and Shield Advanced. Includes 3 architecture patterns (NGINX/EC2, Lambda, API Gateway) with rate-limiting strategies that prevent false-positive blocks during mass player reconnection events.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:17:01+00:00

### Short excerpt (up to 300 words)

> **DDoS Protection**: WAF rate npm install cd test-client npx ts-node src/comparison-test.ts --endpoint CloudFront + WAF +

### README headings

- 🎮 Player Gateway — Edge Security & DDoS Protection demo
- What This Is
- Why These Patterns Matter
- Patterns
- Pattern 1: CloudFront + ALB + NGINX/EC2
- Pattern 2: CloudFront + ALB + Lambda
- Pattern 3: CloudFront + API Gateway + Lambda
- Key Features Demonstrated
- Quick Start
- Install
- Deploy (requires AWS credentials configured)
- Running the Demo
- Get your endpoint from CDK outputs after deployment
- Full 7-phase demo (reconnection storm + rate-limit trigger + bypass proof)
- 3-way architecture comparison (NGINX vs Lambda vs API GW)
- Load test
- Demo Phases
- WAF Rules
- Project Structure
- Live URLs
- Cost
- Account
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features Demonstrated

> **DDoS Protection**: WAF rate

### Getting started and usage: Install

> npm install cd test-client

### Architecture and design: 3-way architecture comparison (NGINX vs Lambda vs API GW)

> npx ts-node src/comparison-test.ts --endpoint

### Limitations and security: 🎮 Player Gateway — Edge Security & DDoS Protection demo

> CloudFront + WAF +

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 159,569 |
| JavaScript | 7,349 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/aws-lambda, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, constructs, eslint, jest, source-map-support, ts-jest, ts-node, typescript
- test-client/package.json (capture: captured) — dependency clues: @types/node, axios, commander, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-26T22:03:50Z
- Last pushed: 2026-10-26T22:03:51Z
- Topics: api-gateway, aws-cdk, cloudfront, ddos-protection, gaming, ja4-fingerprint, lambda, nginx, rate-limiting, serverless, shield-advanced, waf

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-player-gateway-for-live-games-with-cloudfront)
- [README](https://github.com/aws-samples/sample-player-gateway-for-live-games-with-cloudfront/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-player-gateway-for-live-games-with-cloudfront/issues)
- [Releases](https://github.com/aws-samples/sample-player-gateway-for-live-games-with-cloudfront/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
