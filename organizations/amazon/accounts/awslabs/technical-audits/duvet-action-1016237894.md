# awslabs/duvet-action

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/duvet-action
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:28:56+00:00

## Project purpose

This action builds and installs Duvet, generates a compliance report via a provided script, and publishes the result to an S3 bucket.

## Why this project is used

This action builds and installs Duvet, generates a compliance report via a provided script, and publishes the result to an S3 bucket.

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

- Example usage:: runs-on: ubuntu-latest
- Example usage:: - uses: actions/checkout@v3
- Example usage:: - uses: awslabs/duvet-action@v1
- Example usage:: report-script: compliance/generate_report.sh
- Example usage:: role-to-assume: arn:aws:iam::123456789:role/GitHubOIDCRole
- Example usage:: role-session-name: GithubActionSession
- Example usage:: aws-s3-bucket-name: s2n-tls-ci-artifacts
- Example usage:: aws-s3-region: us-west-2

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/duvet-action/blob/main/README.md
- README SHA: 158ecf851cd35573fbe0a413f646dd29deb33908
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: d51aa337063724b992c8c2ad72491d811f25a714096f943d88cdbce2b8dd54eb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
