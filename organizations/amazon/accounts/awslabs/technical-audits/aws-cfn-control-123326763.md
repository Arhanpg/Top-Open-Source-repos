# awslabs/aws-cfn-control

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cfn-control
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:53:49+00:00

## Project purpose

AWS-CFN-Control provides a command line interface to quickly deploy and redeploy AWS CloudFormation stacks. The cfnctl command provides the core functionality, with several other commands that will find AMI info, get stack status, build CloudFormation mappings, and other features. AWS CFN Control will handle CloudFormation templates that have parameters, and you want to create stacks with the same parameters in multiple regions, or you want to change just a few parameters values for a new stack.

## Why this project is used

AWS-CFN-Control is an interface that provides a way to quickly deploy and redeploy CloudFormation stacks from the command line. The cfnctl command provides the core functionality, with several other commands that will find AMI info, get stack status, build CloudFormation mappings, and other features.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: include
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: _tests/test.sh, aws-cfn-control/awscfnctl/__init__.py, aws-cfn-control/awscfnctl/add_ena_vfi.sh, aws-cfn-control/awscfnctl/asgctl.py

## Setup and usage

- Installation: pip install aws-cfn-control

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cfn-control/blob/master/README.md
- README SHA: 241ce7cab6e33330eb8cc29e872d2a0d40427c9d
- Manifests: requirements.txt, aws-cfn-control/setup.py
- Sampled source files: _tests/test.sh, aws-cfn-control/awscfnctl/__init__.py, aws-cfn-control/awscfnctl/add_ena_vfi.sh, aws-cfn-control/awscfnctl/asgctl.py
- Git tree state: captured
- Evidence fingerprint: 9dcb97702e78f969bfeaa7a6b43b4d9778cc5fd020d2026db63137b71c0dc401

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
