# aws/aws-ec2-instance-connect-cli

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-ec2-instance-connect-cli
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:49:56+00:00

## Project purpose

**_[IMPORTANT]_ Since June 2023, the AWS CLI includes the ssh command. The AWS CLI ssh command allows you to connect to your instances directly over the internet or to instances in a private subnet using EC2 Instance Connect. We strongly recommend using the AWS CLI ssh command rather than this package.

## Why this project is used

This is an all-in-one client for EC2 Instance Connect that handles key brokerage and establishing connection to EC2 Instances through an interface near-identical to standard system ssh, sftp, and other utilities.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: botocore, cryptography, pytest, pytest-cov, setuptools
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: doc/source/conf.py, ec2instanceconnectcli/__init__.py, ec2instanceconnectcli/ec2_util.py, ec2instanceconnectcli/EC2InstanceConnectCLI.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-ec2-instance-connect-cli/blob/master/README.md
- README SHA: 24e9267ec993b21408344d1f32752db174de506e
- Manifests: requirements.txt, setup.py, doc/Makefile
- Sampled source files: doc/source/conf.py, ec2instanceconnectcli/__init__.py, ec2instanceconnectcli/ec2_util.py, ec2instanceconnectcli/EC2InstanceConnectCLI.py
- Git tree state: captured
- Evidence fingerprint: e593c8193bf372e72ead137bcd82a025dfd825657c278c774fd0ac857c66b458

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
