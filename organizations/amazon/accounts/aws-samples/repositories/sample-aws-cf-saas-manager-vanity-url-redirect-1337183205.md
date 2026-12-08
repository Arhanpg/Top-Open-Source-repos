# aws-samples/sample-aws-cf-saas-manager-vanity-url-redirect

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-cf-saas-manager-vanity-url-redirect](https://github.com/aws-samples/sample-aws-cf-saas-manager-vanity-url-redirect)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-cf-saas-manager-vanity-url-redirect/blob/main/README.md)
- README blob SHA: 1273450ded5dcc8c855d62fbd4d43594dd8d6788
- README bytes captured: 22648
- README truncated at capture limit: False
- Repository ID: 1337183205
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-tenant vanity-URL redirect on Amazon CloudFront SaaS Manager with Lambda@Edge (AWS CDK sample)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:26:47+00:00

### Short excerpt (up to 300 words)

> git clone <your-fork-url> cd 1. A user requests An AWS account and See SECURITY.md. Highlights: open-redirect

### README headings

- Sample: Multi-tenant Vanity-URL Redirect with Amazon CloudFront SaaS Manager
- Who this is for
- Key concepts
- How it works
- Prerequisites
- Where you run this from (Windows / Mac / Linux / EC2 / CloudShell)
- Choose your domain type — CNAME (subdomain) vs A record (apex)
- Quick Start
- Phase 1 — core redirect distribution (your domain + ACM certificate)
- Deployment pauses while ACM validates the certificate: add the DNS-validation
- CNAME shown in the ACM console (or stack events) at your DNS provider.
- Once the cert issues and the stack completes, note the DistributionDomain output:
- Completing ACM certificate validation (the deploy pauses here)
- expect the _<value>.<id>.acm-validations.aws. target
- Phase 2 — a real custom domain with a per-tenant managed certificate
- (a) Infrastructure only: template distribution + connection group
- (b) In YOUR DNS, add the record for your domain type and verify it resolves.
- Subdomain -> CNAME (primary path);  Apex -> A records to Anycast IPs.
- See "Configure DNS records" below for the exact record tables + dig checks.
- (c) Create the tenant + managed certificate
- Add more tenants (multi-tenant demo)
- 1) add DNS CNAME:  book -> <RoutingEndpoint>   (in your DNS)
- 2) redeploy with both subdomains
- 3) seed its target
- Context flags
- Configure DNS records
- Subdomain (CNAME) — primary path
- expect: <RoutingEndpoint>.   e.g. dxxxxxxxx.cloudfront.net.
- no dig? open: https://dns.google/resolve?name=vanity.example.com&type=CNAME
- Apex / root domain (A record) — <a name="for-apex-domains-root-domains"></a>reference

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> git clone <your-fork-url> cd

### Architecture and design: How it works

> 1. A user requests

### Technology and requirements: Prerequisites

> An AWS account and

### Limitations and security: Security

> See SECURITY.md. Highlights: open-redirect

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 37,110 |
| Shell | 1,990 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-08-25T17:32:53Z
- Last pushed: 2026-08-25T14:59:23Z
- Topics: aws, aws-cdk, cloudfront, lambda-edge, multi-tenant, saas

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-cf-saas-manager-vanity-url-redirect)
- [README](https://github.com/aws-samples/sample-aws-cf-saas-manager-vanity-url-redirect/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-cf-saas-manager-vanity-url-redirect/issues)
- [Releases](https://github.com/aws-samples/sample-aws-cf-saas-manager-vanity-url-redirect/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
