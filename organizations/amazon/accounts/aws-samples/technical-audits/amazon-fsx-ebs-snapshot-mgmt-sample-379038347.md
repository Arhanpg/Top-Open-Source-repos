# aws-samples/amazon-fsx-ebs-snapshot-mgmt-sample

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-fsx-ebs-snapshot-mgmt-sample
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:28:48+00:00

## Project purpose

--------------------------------------------------------------------

## Why this project is used

--------------------------------------------------------------------

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/sfn-trigger/lambda_function.py, lambda/snap-manager/lambda_function.py

## Setup and usage

- Usage Notes: * The Amazon EventBridge rule which invokes the SnapshotMgmt-SFNTrigger lambda function based upon a schedule is deployed as part of the solution in a 'DISABLED' state. You may either manually 'ENABLE' it after deployment, or modify the 'State' property of the 'SFNTriggerLambdaEventRule' resource in the 'snapshot-management.yaml' Cloudformation tem
- Usage Notes: * If you would like to change the tag key and value that are used to locate the FSx file systems and EC2 instances, those are specified as 'Environment' > 'Variables' properties on the 'SFNTriggerLambda' resource in the 'snapshot-management.yaml' Cloudformation template.
- Usage Notes: * If you need to perform any Pre or Post steps prior to creating the EBS volume snapshots, there are placeholder steps in the SSM automation document named 'PreSnapshotExecution' and 'PostSnapshotExecution'. You may insert your custom code in these SSM document steps. The Cloudformation resource name for the SSM automation document is 'EBSVolumeSna
- Usage Notes: * By default the operating system EBS volume is excluded from the EBS snapshot process. If you wish to exclude addtional volumes you may modify the code in the SSM automation document 'Vss-Snapshot' function with conditional logic to include additional 'DeviceName' values.
- Usage Notes: * An attempt is made to create the EBS volume snapshots as 'application-consistent' snapshots, if this is successful the snapshots will have a tag of 'AppConsistent=True'. You can read more about this process in the EC2 documentation.
- Usage Notes: - https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/application-consistent-snapshots.html

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-fsx-ebs-snapshot-mgmt-sample/blob/main/README.md
- README SHA: 7ef6ff2cfc2375b2915c50b6a833ab0bb0d5f567
- Manifests: none
- Sampled source files: lambda/sfn-trigger/lambda_function.py, lambda/snap-manager/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: ae10c52a3a36d76c808a8b333cc7ad5accfe43fb5708fa510071ce7fda978306

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
