# awslabs/aws-systems-manager

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-systems-manager
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:07:29+00:00

## Project purpose

Welcome to the Systems Manager community! Systems Manager allows you to automate common administrative tasks across resources on AWS and on-premises. Using Systems Manager, you can group resources by application and automate operational tasks on those resources. For example, you can remotely manage, collect inventory, patch, and configure your grouped resources.

## Why this project is used

Artifacts for use with AWS Systems Manager

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile, PowerShell, Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, boto3, demjson, mock
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Compliance/InSpec/PortCheck/controls/linux_ssh_port_check.rb, Compliance/InSpec/PortCheck/controls/windows_rdp_port_check.rb, Documents/Automation/ASGChangeStandbyState/Documents/Lambdas/change_asg_state.py, Documents/Automation/ASGChangeStandbyState/Setup/create_document.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-systems-manager/blob/master/README.md
- README SHA: acbcb5e168dd979a2f19562cf9018c30cd07852e
- Manifests: Documents/Automation/requirements.txt, Documents/Automation/ASGChangeStandbyState/Makefile, Documents/Automation/AttachEBSVolumes/Makefile, Documents/Automation/AttachIAMToInstance/Makefile, Documents/Automation/ConfigureCloudWatchOnEC2Instance/Makefile, Documents/Automation/CopySnapshot/Makefile
- Sampled source files: Compliance/InSpec/PortCheck/controls/linux_ssh_port_check.rb, Compliance/InSpec/PortCheck/controls/windows_rdp_port_check.rb, Documents/Automation/ASGChangeStandbyState/Documents/Lambdas/change_asg_state.py, Documents/Automation/ASGChangeStandbyState/Setup/create_document.py
- Git tree state: captured
- Evidence fingerprint: 9c5ec8b9b782f9e1037260ecb014619390dbac3e22dfc8f41d390eb9efc365a1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
