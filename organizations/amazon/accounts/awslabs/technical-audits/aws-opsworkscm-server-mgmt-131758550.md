# awslabs/aws-opsworkscm-server-mgmt

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-opsworkscm-server-mgmt
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:41:07+00:00

## Project purpose

aws-opsworkscm-server-mgmt sets up a pipeline that manages OpsWorks Configuration Manager server instances (such as OpsWorks Chef Automate and/or OpsWorks Puppet Enterprise) based on a configuration file (opsworkscmconfig.json). The pipeline can identify a "rogue" instances (defined by those instances that does not have an entry in the opsworkscmconfig.json) and optionally remove the instances. The pipeline currently supports single account and multi region for now but the effort is under way to support multi account and multi region instances.

## Why this project is used

aws-opsworkscm-server-mgmt sets up a pipeline that manages OpsWorks Configuration Manager server instances (such as OpsWorks Chef Automate and/or OpsWorks Puppet Enterprise) based on a configuration file (opsworkscmconfig.json). The pipeline can identify a "rogue" instances (defined by those instances that does not have an entry in the opsworkscmconfig.json) and optionally remove the instances. The pipeline currently supports single account and multi region for now but the effort is under way to support multi account and multi region instances.

## Core features

- Cross account provisioning support: Cross account provisioning support
  - Evidence: README.md#Upcoming Features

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

- Pipeline Installation: ***Installation***: In order to deploy the pipeline, please execute the deploy-pipeline.sh script:
- Pipeline Installation: aws cloudformation create-stack --stack-name opsworkscm-stack1 \
- Pipeline Installation: --template-body file://opsworkscm-server-mgmt-pipeline-cfn.yaml \
- Pipeline Installation: --parameters file://opsworkscm-server-mgmt-pipeline-params.json \
- Pipeline Installation: --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM
- Pipeline Uninstallation: aws cloudformation delete-stack --stack-name opsworkscm-stack1

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-opsworkscm-server-mgmt/blob/master/README.md
- README SHA: 41fc5d0c0c7e07361f935f8574b2f730930306fd
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 707391cdf08e7c12d8b7b5b54b6535e97c4d04da87766729934bb6ed4cf9f18f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
