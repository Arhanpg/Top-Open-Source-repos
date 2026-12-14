# aws-samples/acmpca-hierarchy

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/acmpca-hierarchy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-14T09:12:27+00:00

## Project purpose

Large organizations often build a public key infrastructure (PKI) inside the AWS cloud, intended for private use within an organization. With AWS Private Certificate Authority (AWS Private CA), you create your own CA hierarchy and issue certificates with it for authenticating internal users, computers, applications, services, servers, and other devices, and for signing computer code. Certificates issued by a private CA are trusted only within your organization, not on the public internet.

## Why this project is used

An AWS CloudFormation template for the rapid deployment of a multi-level CA hierarchy and consistent provisioning experience. Optionally use AWS Resource Access Manager (AWS RAM) to securely share the CA within your AWS Organizations, centralizing the CA while using the AWS RAM to manage the permissions.  Optionally use Amazon S3 to store the CRL and access logs.

## Core features

No separately supported feature list extracted.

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

- Usage: - Use the AWS CloudFormation template via either the AWS console or AWS Command Line Interface (CLI).
- Usage: - The template parameter descriptions walk you through the console usage.
- Usage: - See the Test Cases below for CLI usage.

## Limitations and caveats

- Limitations: - AWS recommends using Amazon CloudFront to serve CRLs to clients, see Enable S3 Block Public Access (BPA) with CloudFront. This AWS CloudFormation template does not have CloudFront creation capabilities at this time. One may add this capability to the template themselves or enable it manually after stack creation.
- Limitations: - This AWS CloudFormation template does not have OCSP enablement capabilities at this time. One may add this capability to the template themselves or enable it manually after stack creation.
- Limitations: - This AWS CloudFormation template does not enable permissions for ACM at this time, see AWS::ACMPCA::Permission. This is only needed for the ACM principal to renew private PKI certificates requested through ACM and residing in the same AWS account as the CA.One may add this capability to the template themselves or enable it manually after stack cr
- Limitations: - Private CA Connectors for AD and SCEP require prerequisites that are out of scope for this solution.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/acmpca-hierarchy/blob/main/README.md
- README SHA: 28bb25e6b63c7be65d3d6347f1aea64fb8ed0522
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: e0fca30c717398c51999e455c382c53867a9db6484c6ffaaed65f89d3cfd2075

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
