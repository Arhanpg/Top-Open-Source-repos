# awslabs/consolidated-organizations-wide-cases-activity

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/consolidated-organizations-wide-cases-activity
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:56:25+00:00

## Project purpose

Consolidated Organizations-wide Case Activity (COCA) is a solution consisting in a data collection framework and a dashboard that allows customers to centrally monitor and extract insights from their case activity. The dashboard is hosted in QuickSight and the whole solution is made available as a set of CloudFormation templates. The dashboard provides visualisations for customer to quickly view cases by status, severity, AWS account, AWS service and such as top service code and top movers. Users of the solution are able to view the support cases for all accounts in their AWS Organization(s) in a single dashboard.

## Why this project is used

Consolidated Organizations-wide Case Activity (COCA) is a solution consisting in a data collection framework and a dashboard that allows customers to centrally monitor and extract insights from their case activity. The dashboard is hosted in QuickSight and the whole solution is made available as a set of CloudFormation templates. The dashboard provides visualisations for customer to quickly view cases by status, severity, AWS account, AWS service and such as top service code and top movers. Users of the solution are able to view the support cases for all accounts in their AWS Organization(s) in a single dashboard.

## Core features

- Centralized dataset and dashboard: This solution builds a central dataset of all cases activity for all AWS accounts. A dashboard is available to visualize the : Centralized dataset and dashboard: This solution builds a central dataset of all cases activity for all AWS accounts. A dashboard is available to visualize the content of the dataset.
  - Evidence: README.md#Key features
- Support for multiple Organizations: This solution can be used for multiple AWS Organizations. The dashboard provide controls to filter based on parent Organizat: Support for multiple Organizations: This solution can be used for multiple AWS Organizations. The dashboard provide controls to filter based on parent Organization, or Organizational Units.
  - Evidence: README.md#Key features
- Ease of deployment: The whole solution can be deployed and updated with a CloudFormation stack. No need to run awscli commands or python scripts for deployment.: Ease of deployment: The whole solution can be deployed and updated with a CloudFormation stack. No need to run awscli commands or python scripts for deployment.
  - Evidence: README.md#Key features
- Customizable import of historical data: This solution ships with a post deployment script allowing the import of historical data with a customizable lookback pe: Customizable import of historical data: This solution ships with a post deployment script allowing the import of historical data with a customizable lookback period (defaults to 120 days).
  - Evidence: README.md#Key features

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

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/getCasesHistory.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/consolidated-organizations-wide-cases-activity/blob/main/README.md
- README SHA: d70fab65b9d2721990347f08f225de9faafd814c
- Manifests: none
- Sampled source files: scripts/getCasesHistory.py
- Git tree state: captured
- Evidence fingerprint: 8c9c7fc726c1df8d06c5d4179cf0511d146d43ad7168f2fffe1fed891adbeb58

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
