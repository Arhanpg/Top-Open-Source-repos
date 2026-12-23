# aws-samples/amazon-cloudfront-dynamic-websites

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudfront-dynamic-websites
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:23:27+00:00

## Project purpose

Amazon CloudFront can be used for dynamic content delivery. These are sites with personalized and dynamic web content that are not cacheable. Examples include blog, e-commerce, news, travel and retail web sites.

## Why this project is used

Sample AWS CloudFormation template to create CloudFront distribution for dynamic content websites

## Core features

- Enable Security headers response policy: Enable Security headers response policy
  - Evidence: README.md#Security features
- Require HTTPS for all communications between viewers and CloudFront: Require HTTPS for all communications between viewers and CloudFront
  - Evidence: README.md#Security features
- (Optional) Create AWS WAF Web ACL with common AWS Managed Rules enabled and associate with CloudFront to provide layer 7 protection: (Optional) Create AWS WAF Web ACL with common AWS Managed Rules enabled and associate with CloudFront to provide layer 7 protection
  - Evidence: README.md#Security features

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

- Security features: The following security features are enabled
- Security features: 1. Enable Security headers response policy
- Security features: 1. Require HTTPS for all communications between viewers and CloudFront
- Security features: 1. (Optional) Create AWS WAF Web ACL with common AWS Managed Rules enabled and associate with CloudFront to provide layer 7 protection
- Security features: In addition, the use of CloudFront provides layer 3 and layer 4 DDoS protection at the edge network and ensures that only well-form HTTP/HTTPS requests are sent to origin.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudfront-dynamic-websites/blob/main/README.md
- README SHA: 4111753ada365a2f8a6e94a2b6ab53db4505bb6a
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: da9f10dbc35686d0c93e16939818efa95d14d2eb61d8c8e3755e44a8d2080d1b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
