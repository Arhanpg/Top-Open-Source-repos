# aws-ia/terraform-aws-storagegateway

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-storagegateway
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T08:06:25+00:00

## Project purpose

This repository contains Terraform code which creates resources required to run Storage Gateway in AWS and on premises.

## Why this project is used

This repository contains Terraform code which creates resources required to run Storage Gateway in AWS and on premises.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL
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

- Usage with VMware S3 File Gateway module: Link to the S3 SMB Storage Gateway example for VMware: s3-smb-filegateway-vmware
- Usage with Amazon EC2 File Gateway module: Link to the S3 NFS Storage Gateway example for Amazon EC2: s3-nfs-filegateway-ec2

## Limitations and caveats

- Storage Gateway Security Group Configuration for EC2 Gateway: You can optionally create the security group and the required rules required for your gateway by setting create\_security\_group = true. You can also limit access to range of ingress CIDR blocks in your network from where you require access to the storage gateway by modifying ingress\_cidr\_blocks attributes as shown in the example below.
- Storage Gateway Security Group Configuration for EC2 Gateway: The module also includes the ingress\_cidr\_block\_activation variable specifically to limit access to the CIDR block of the client machine that activates the storage gateway on port 80. This Security Group rule can be optionally removed once the gateway is activated. The source code of the security group configuration can be found in modules/ec2-s
- Storage Gateway Security Group Configuration for EC2 Gateway: source = "aws-ia/storagegateway/aws//modules/ec2-sgw"
- Storage Gateway Security Group Configuration for EC2 Gateway: subnet_id = var.subnet_id
- Storage Gateway Security Group Configuration for EC2 Gateway: ingress_cidr_block_activation = "10.0.0.1/32"
- Storage Gateway Security Group Configuration for EC2 Gateway: ingress_cidr_blocks = ["172.16.0.0/24", "172.16.10.0/24"]
- Storage Gateway Security Group Configuration for EC2 Gateway: create_security_group = true
- Storage Gateway Security Group Configuration for EC2 Gateway: To use your own security groups, set create\_security\_group = false and provide a list of security group IDs:

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-storagegateway/blob/main/README.md
- README SHA: c0d14aa87be1dab77925e0fc3f4613b6956748ae
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 41ab09fc437e05c24cfda5ec5bb9e9abf3f9925e69c236058ee376b95f97ca2f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
