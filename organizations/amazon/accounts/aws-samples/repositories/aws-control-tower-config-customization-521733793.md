# aws-samples/aws-control-tower-config-customization

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-control-tower-config-customization](https://github.com/aws-samples/aws-control-tower-config-customization)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-control-tower-config-customization/blob/main/README.md)
- README blob SHA: 0020508c1116c2327ec041a458ecdfc0d57c3c1d
- README bytes captured: 13728
- README truncated at capture limit: False
- Repository ID: 521733793
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T06:07:18+00:00

### Short excerpt (up to 300 words)

> ConfigRecorderStrategy: INCLUSION ConfigRecorderIncludedResourceTypes: "AWS::IAM::Role,AWS::IAM::Policy,AWS::S3::Bucket,AWS::KMS::Key"

### README headings

- Customize AWS Config resource tracking in AWS Control Tower environment
- CloudFormation Parameters
- Account Selection Modes
- EXCLUSION Mode (Default)
- INCLUSION Mode
- Important Warning
- Mandatory Settings
- CloudFormationVersion
- SourceS3Bucket
- Account Selection Settings
- AccountSelectionMode
- ExcludedAccounts
- IncludedAccounts
- Recording Strategy Settings
- ConfigRecorderStrategy
- ConfigRecorderExcludedResourceTypes
- ConfigRecorderIncludedResourceTypes
- Recording Frequency Settings
- ConfigRecorderDefaultRecordingFrequency
- ConfigRecorderDailyResourceTypes
- ConfigRecorderDailyGlobalResourceTypes
- Usage Examples
- Example 1: Exclude specific high-volume resource types
- Example 2: Only track security-critical resources with daily recording
- Example 3: Mixed recording frequencies for cost optimization
- Example 4: Using INCLUSION mode to target specific workload accounts
- Example 5: Using EXCLUSION mode (default behavior)
- Example 6: Switching from EXCLUSION to INCLUSION mode
- ExcludedAccounts parameter is ignored when AccountSelectionMode is INCLUSION
- Backward Compatibility

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Example 2: Only track security-critical resources with daily recording

> ConfigRecorderStrategy: INCLUSION ConfigRecorderIncludedResourceTypes: "AWS::IAM::Role,AWS::IAM::Policy,AWS::S3::Bucket,AWS::KMS::Key"

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 27,611 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 60
- Forks at capture: 51
- Last updated: 2026-11-23T10:49:56Z
- Last pushed: 2026-09-03T02:21:25Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-control-tower-config-customization)
- [README](https://github.com/aws-samples/aws-control-tower-config-customization/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-control-tower-config-customization/issues)
- [Releases](https://github.com/aws-samples/aws-control-tower-config-customization/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
