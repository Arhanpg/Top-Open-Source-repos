# awslabs/ami-builder-packer

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ami-builder-packer
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:54:44+00:00

## Project purpose

This Packer AMI Builder creates a new AMI out of the latest Amazon Linux AMI, and also provides a cloudformation template that leverages AWS CodePipeline to orchestrate the entire process.

## Why this project is used

An example of an AMI Builder using CI/CD with AWS CodePipeline, AWS CodeBuild, Hashicorp Packer and Ansible.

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

No setup information established.

## Limitations and caveats

- Known issues: * ~~Currently, Packer doesn't work with ECS IAM Roles (also used by CodeBuild)~~
- Known issues: - ~~That's why we build a credentials file that leverages temporary credentials in the buildspec~~
- Known issues: - ~~When Packer supports this feature, this will no longer be necessary~~
- Known issues: * If Build process fails and within AWS CodeBuild Build logs you find the following line Timeout waiting for SSH., it means either
- Known issues: - A) You haven't chosen a VPC Public Subnet, and therefore Packer cannot connect to the instance
- Known issues: - B) There may have been a connectivity issue between Packer and EC2; retrying the build step within AWS CodePipeline should work just fine

## Evidence and provenance

- README: https://github.com/awslabs/ami-builder-packer/blob/master/README.md
- README SHA: 8c059a38ef7e91a2991572daad6639f1b435e72c
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: ee2f4c664fadc24c8310af706e727f10885e6675b877d188a616df67ba365347

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
