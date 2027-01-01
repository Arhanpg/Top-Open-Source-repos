# aws-samples/amazon-guardduty-alexa-sample

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-guardduty-alexa-sample
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:47:04+00:00

## Project purpose

Deploy a sample custom Alexa skill and use an Alexa-enabled device, such as Amazon Echo to obtain information about GuardDuty findings across your AWS accounts and regions. This will enable you to quickly understand current GuardDuty finding statistics and details through the Alexa voice interface. The information provided by this sample skill is intended to give you a broad overview of GuardDuty finding statistics, severities and descriptions. With this information, you may wish to log into the GuardDuty console or another analysis tool to drill further into the findings data.

## Why this project is used

Alexa GuardDuty Sample Skill

## Core features

- Multi-Region support: Multi-Region support
  - Evidence: README.md#Features
- DetectorId auto discovery: DetectorId auto discovery
  - Evidence: README.md#Features
- "Ask GuardDuty to get Flash Briefing" powered by get_findings_statistics. Uses an environment variable with comma separated region ids.: "Ask GuardDuty to get Flash Briefing" powered by get_findings_statistics. Uses an environment variable with comma separated region ids.
  - Evidence: README.md#Features
- Response provides high / med / low severity labels: Response provides high / med / low severity labels
  - Evidence: README.md#Features
- Instance Id / IP redaction: Instance Id / IP redaction
  - Evidence: README.md#Features
- Error detection for disabled / regions not configured: Error detection for disabled / regions not configured
  - Evidence: README.md#Features
- CloudFormation deployment for Lambda component: CloudFormation deployment for Lambda component
  - Evidence: README.md#Features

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

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/lambda_function.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-guardduty-alexa-sample/blob/master/README.md
- README SHA: a679a7fe81cfcffe4c50b6a5dc328dd69b334cc9
- Manifests: none
- Sampled source files: lambda/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: bafab73f772fd5027bcbaa07e2130aea1651e73637b807169d5e2926c8978ce6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
