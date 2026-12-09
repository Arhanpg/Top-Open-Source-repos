# aws-samples/WorkSpaces-CloudWatch-InternetMonitor-Queries

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/WorkSpaces-CloudWatch-InternetMonitor-Queries
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:30:47+00:00

## Project purpose

This repository hosts a PowerShell module to help administrators query the CloudWatch Internet Monitor Logs and get insights into the WorkSpaces connected to a specific ISP, ASN, City, State or Country. Administrators can gather information on active health events WorkSpace administrators can with calling Get-ConnectedWSLocations to see details on where users are connecting to WorkSpaces. In addition, the Get-ImpactedWorkSpaces will show details on specific users specified in the parameters. For information on WorkSpaces Clients that are in Technical Guidance or End of Life, Get-WksEolClients will return details on the WorkSpaces, and optionally on the user connecting to the WorkSpace. Finally, the Get-CWLogResults will allow further custom queries to dive into the logs.

## Why this project is used

This repository hosts a PowerShell module to help administrators query the CloudWatch Internet Monitor Logs and get insights into the WorkSpaces connected to a specific ISP, ASN, City, State or Country. Administrators can gather information on active health events WorkSpace administrators can with calling Get-ConnectedWSLocations to see details on where users are connecting to WorkSpaces. In addition, the Get-ImpactedWorkSpaces will show details on specific users specified in the parameters. For information on WorkSpaces Clients that are in Technical Guidance or End of Life, Get-WksEolClients will return details on the WorkSpaces, and optionally on the user connecting to the WorkSpace. Finally, the Get-CWLogResults will allow further custom queries to dive into the logs.

## Core features

No separately supported feature list extracted.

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

- Usage: To review cmdlet usage, you can run Get-Help against the cmdlets after importing the module. For example:

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/WorkSpaces-CloudWatch-InternetMonitor-Queries/blob/main/README.md
- README SHA: 1595a274ef318cbb7e8d021210ef9924c70f5cdc
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: bba2f6570dfe16121c780813a3511430f2aa9d88d28b718ee07e92e2450549ac

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
