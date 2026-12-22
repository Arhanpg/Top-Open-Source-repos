# awslabs/aws-config-engine-for-compliance-as-code

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-config-engine-for-compliance-as-code
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:38:55+00:00

## Project purpose

**This project is not maintained any more: please reachout to rdk-maintainers@amazon.com for any questions.** **Please checkout branch Version2 for latest features which support a more complicated use cases and this version will remain as a minimum vialbe product**

## Why this project is used

Manage AWS Config Rules at scale in AWS multi-account and/or multi-region environment; with fully configurable deployment (RuleSets) and analytics.

## Core features

- Analyze current situation and trends from the compliance account as all data are pushed in a Datalake.: Analyze current situation and trends from the compliance account as all data are pushed in a Datalake.
  - Evidence: README.md#Key Features
- Use your favorite analytics tool (Amazon QuickSight, Tableau, Splunk, etc.) as the data is formatted to be directly consumable.: Use your favorite analytics tool (Amazon QuickSight, Tableau, Splunk, etc.) as the data is formatted to be directly consumable.
  - Evidence: README.md#Key Features
- Classify your AWS accounts to deploy only relevant Config Rules depending of your classification (e.g. application type, resilience, stage, sensitvity, etc.).: Classify your AWS accounts to deploy only relevant Config Rules depending of your classification (e.g. application type, resilience, stage, sensitvity, etc.).
  - Evidence: README.md#Key Features
- Ensure that the deployed Rules in each Account are always up-to-date.: Ensure that the deployed Rules in each Account are always up-to-date.
  - Evidence: README.md#Key Features
- Store all historical data of all the changes by storing the compliance record in a centralized and durable Amazon S3 bucket.: Store all historical data of all the changes by storing the compliance record in a centralized and durable Amazon S3 bucket.
  - Evidence: README.md#Key Features
- Deploy easily in 100s of accounts: by having a 1-step process for any new application account via AWS CloudFormation.: Deploy easily in 100s of accounts: by having a 1-step process for any new application account via AWS CloudFormation.
  - Evidence: README.md#Key Features
- Protect the code base: by centralizing the code base of all the compliance-as-code rules in a dedicated "Compliance Account".: Protect the code base: by centralizing the code base of all the compliance-as-code rules in a dedicated "Compliance Account".
  - Evidence: README.md#Key Features
- Make use of the AWS Config Rules Dashboard to display the details of compliance status of your AWS resources by setting up Config Aggregator.: Make use of the AWS Config Rules Dashboard to display the details of compliance status of your AWS resources by setting up Config Aggregator.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: rules/COMPLIANCE_RULESET_LATEST_INSTALLED/COMPLIANCE_RULESET_LATEST_INSTALLED.py, rules/COMPLIANCE_RULESET_LATEST_INSTALLED/COMPLIANCE_RULESET_LATEST_INSTALLED_test.py, rules/EBS_ENCRYPTED_VOLUMES_V2/EBS_ENCRYPTED_VOLUMES_V2.py, rules/EBS_ENCRYPTED_VOLUMES_V2/EBS_ENCRYPTED_VOLUMES_V2_test.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-config-engine-for-compliance-as-code/blob/master/README.md
- README SHA: 496bf7debe7f627cfbabef45632a42525028a40f
- Manifests: none
- Sampled source files: rules/COMPLIANCE_RULESET_LATEST_INSTALLED/COMPLIANCE_RULESET_LATEST_INSTALLED.py, rules/COMPLIANCE_RULESET_LATEST_INSTALLED/COMPLIANCE_RULESET_LATEST_INSTALLED_test.py, rules/EBS_ENCRYPTED_VOLUMES_V2/EBS_ENCRYPTED_VOLUMES_V2.py, rules/EBS_ENCRYPTED_VOLUMES_V2/EBS_ENCRYPTED_VOLUMES_V2_test.py
- Git tree state: captured
- Evidence fingerprint: f7c5a26d190c63c941335f3cbe28dc0240ccc64e77f8fe38c809e70f27cbfb0a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
