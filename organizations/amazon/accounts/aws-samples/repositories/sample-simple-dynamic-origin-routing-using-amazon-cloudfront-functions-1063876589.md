# aws-samples/sample-simple-dynamic-origin-routing-using-amazon-cloudfront-functions

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-simple-dynamic-origin-routing-using-amazon-cloudfront-functions](https://github.com/aws-samples/sample-simple-dynamic-origin-routing-using-amazon-cloudfront-functions)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-simple-dynamic-origin-routing-using-amazon-cloudfront-functions/blob/main/README.md)
- README blob SHA: b32362c0e70f2e6c53bdd151b8c77246fe4238e6
- README bytes captured: 28580
- README truncated at capture limit: False
- Repository ID: 1063876589
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project demonstrates dynamic business logic routing at the edge using Amazon CloudFront Functions and Amazon CloudFront Key Value Store (KVS)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:34:24+00:00

### Short excerpt (up to 300 words)

> The demo creates: **Multiple { "__default__": "primary-origin.example.com", "0": The demo creates: **Multiple AWS CLI configured with DNS-based routing has fundamental

### README headings

- Amazon CloudFront Programmable Origin Routing Demo
- Use Cases Enabled
- Architecture Overview
- Programmable Routing vs Traditional DNS
- Traditional DNS Routing Limitations
- CloudFront Edge Routing Advantages
- Key Components
- CloudFront Function Origin Router
- Origin Mapping Examples
- Usage
- Prerequisites
- Setup
- Testing Session Stickiness
- User without session - goes to default origin
- User with session ID - always goes to origin 0
- Different user - goes to origin 1
- Implementation Patterns
- Client-Side Session Management
- Server-Side Session Assignment
- Multi-Tenant Isolation
- POST Request Origin Discovery Pattern (can be used for POST requests failovers)
- Use Case Examples
- E-commerce Shopping Cart
- Gaming Sessions
- Development Environments
- Geographic Data Compliance
- POST Request Origin Discovery
- Use Case Diagrams
- Session Stickiness Flow
- WAF-Based Bot Routing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> The demo creates: **Multiple

### Getting started and usage: Origin Mapping Examples

> { "__default__": "primary-origin.example.com", "0":

### Architecture and design: Architecture Overview

> The demo creates: **Multiple

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Traditional DNS Routing Limitations

> DNS-based routing has fundamental

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 83,759 |
| CSS | 13,307 |
| JavaScript | 2,599 |
| HTML | 382 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/aws-lambda, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, ts-node, typescript
- demo-client/package.json (capture: captured) — dependency clues: @eslint/js, @types/react, @types/react-dom, @vitejs/plugin-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, react, react-dom, typescript, typescript-eslint, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 0
- Last updated: 2026-11-17T18:24:08Z
- Last pushed: 2026-08-06T14:00:26Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-simple-dynamic-origin-routing-using-amazon-cloudfront-functions)
- [README](https://github.com/aws-samples/sample-simple-dynamic-origin-routing-using-amazon-cloudfront-functions/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-simple-dynamic-origin-routing-using-amazon-cloudfront-functions/issues)
- [Releases](https://github.com/aws-samples/sample-simple-dynamic-origin-routing-using-amazon-cloudfront-functions/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
