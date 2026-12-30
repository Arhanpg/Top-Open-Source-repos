# awslabs/budget-controls-for-aws

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/budget-controls-for-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:50:42+00:00

## Project purpose

This solution is intended to help new AWS customers control their spend as they learn about AWS services. It is deployed into a single AWS account, and runs within the single AWS region where it is deployed. An AWS CloudFormation template configures several services that will create a budget for a user-defined amount. It will send alerts when that budget is nearing exhaustion. Finally, it will take user-defined action against several compute resources when the budget is about to be met. Storage, networking, and other services are not affected. Currently, this solution supports the following compute resources:

## Why this project is used

This solution is intended to help new AWS customers control their spend as they learn about AWS services. It is deployed into a single AWS account, and runs within the single AWS region where it is deployed. An AWS CloudFormation template configures several services that will create a budget for a user-defined amount. It will send alerts when that budget is nearing exhaustion. Finally, it will take user-defined action against several compute resources when the budget is about to be met. Storage, networking, and other services are not affected. Currently, this solution supports the following compute resources:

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

Architecture is not interpreted in evidence-only mode. Sampled source files: training_session_cap/index.py, training_session_cap/test_index.py

## Setup and usage

- Usage: Budget Controls for AWS uses resource tags to take specified actions on supported resources when the monthly budget is near exhaustion. When a supported resource is missing the required tag, a remediation action is triggered. It adds a tag named "BudgetControlAction" and sets the value to "Inform." When set to this value, nothing will happen to the

## Limitations and caveats

- Limitations: The solution runs in a single account, and is deployed into a single region. If resources are created in a second or multiple regions, the Budget Controls for AWS solution must also be deployed into those regions.
- Limitations: The AWS Config rule that detects missing BudgetControlAction tags or invalid values for those tags is only triggered on configuration changes. If there are resources already provisioned in the AWS account before the Budget Control solution is deployed, it may not assess these resources until the next time they have a configuration change. It is con
- Limitations: OpenSearch Domains can only use the BudgetControlAction tag values "Inform" and "Terminate." The resource cannot be stopped. While the tag value of "Stop" is generally valid, it will not trigger any action on this resource type.
- Limitations: It is important to note that the Budget Controls for AWS solution will not prevent resources from being restarted or created after the Budget has been exceeded and the actions triggered. The action Lambda function is only triggered once, and then an e-mail is sent to the administrator notifying them of the actions that were taken.
- Other limitations specific to the SageMaker training sessions or RFT jobs: - Spend is read from the usage counters on the session or job, which update about once a minute.
- Other limitations specific to the SageMaker training sessions or RFT jobs: - Prices are public list prices. Credits, discounts and private pricing are not applied, so if you pay less, your
- Other limitations specific to the SageMaker training sessions or RFT jobs: bill is lower than the spend shown and a dollar cap stops early. To cap regardless of price, add
- Other limitations specific to the SageMaker training sessions or RFT jobs: BudgetControlMaxBilledTokens.

## Evidence and provenance

- README: https://github.com/awslabs/budget-controls-for-aws/blob/main/README.md
- README SHA: 82532a8524aa76f38744d7fce559425e4f30845c
- Manifests: none
- Sampled source files: training_session_cap/index.py, training_session_cap/test_index.py
- Git tree state: captured
- Evidence fingerprint: 6a055ad8e413fd26cdd40083026503c61a70f3f90c9e37eaf3731d563ece74ce

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
