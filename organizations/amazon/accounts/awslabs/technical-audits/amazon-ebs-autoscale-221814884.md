# awslabs/amazon-ebs-autoscale

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-ebs-autoscale
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:28:06+00:00

## Project purpose

:warning: __DEPRECATION NOTICE__ :warning:

## Why this project is used

Don't run out of disk space on your EC2 instance when generating or working with large files. Automatically add EBS volumes to a filesystem mount point in response to disk utilization.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: install.sh, instance_storage_checker.sh, service/systemd/install.sh, service/systemd/uninstall.sh

## Setup and usage

- Installation: The easiest way to set up an instance is to provide a launch call with the userdata cloud-init script. Here is an example of launching the Amazon ECS-Optimized AMI in us-east-1 using this file:
- Installation: aws ec2 run-instances --image-id ami-5253c32d \
- Installation: --key-name MyKeyPair \
- Installation: --user-data file://./templates/cloud-init-userdata.yaml \
- Installation: --security-group-ids sg-123abc123 \
- Installation: --instance-type t2.micro \
- Installation: --iam-instance-profile Name=MyInstanceProfileWithProperPermissions
- Installation: that installs required packages and runs the initialization script. By default this creates a mount point of /scratch on a encrypted 200GB gp3 EBS volume. To change the mount point, edit the cloud-init script file and supply additional options to the install script to suit your specific needs. Install options are shown below.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-ebs-autoscale/blob/master/README.md
- README SHA: e2cf6974a0fa720e864f9b8754e04cacf848295d
- Manifests: none
- Sampled source files: install.sh, instance_storage_checker.sh, service/systemd/install.sh, service/systemd/uninstall.sh
- Git tree state: captured
- Evidence fingerprint: 3b8fdda7acff22ec7380749a9b94f1631ddc12e39d45f13783edc22e40660e1d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
