# awslabs/amazon-cloudwatch-publisher

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-cloudwatch-publisher
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T13:04:01+00:00

## Project purpose

Amazon CloudWatch provides a wealth of tools for monitoring resources and applications in real-time. However, out-of-the-box support is limited to AWS-native resources (e.g. EC2 instances) or systems compatible with the CloudWatch Agent.

## Why this project is used

Push metrics and logs to CloudWatch from any system that can run Python

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, psutil, requests, timeloop
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: infrastructure/app.py, deploy-cognito.py

## Setup and usage

- Installation: The publisher uses a JSON file to provide configuration. The format of this file is based on the
- Installation: used by the default CloudWatch Agent, but it does not support all those options, and it adds its
- Installation: own unique configuration items. There are example config files in the configs folder of the repository.
- Installation: The location of the config file can be provided to the script via command line parameter, or if
- Installation: omitted it is assumed to be at /opt/aws/amazon-cloudwatch-publisher/etc/amazon-cloudwatch-publisher.json
- Installation: (again to mimic the behavior of the default agent).
- Installation: The config file has three top level keys: agent, metrics, and logs.

## Limitations and caveats

- Limitations: * The system must have a tail command to follow logs; this tool is used since it cleanly
- Limitations: handles edge cases like rotation and files that don't exist yet when the scripts starts.
- Limitations: * No two parsed logs can have the same base filename
- Limitations: * The periodic push from each log file must satisfy the constraints of
- Limitations: adjust logs_collection_interval accordingly
- Limitations: * Hard cap of 50 streamed logs per publisher (matches default query limit for log streams;
- Limitations: we could make multiple calls, but 50 seems like a reasonable maximum for a single instance)

## Evidence and provenance

- README: https://github.com/awslabs/amazon-cloudwatch-publisher/blob/main/README.md
- README SHA: 6e66844c22e3d38b89eca4ce4185c6e87050de3a
- Manifests: requirements.txt
- Sampled source files: infrastructure/app.py, deploy-cognito.py
- Git tree state: captured
- Evidence fingerprint: de9eea500dbd372c33a59ec1091ad855389d01ec01c855699887aa6c4c73e49c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
