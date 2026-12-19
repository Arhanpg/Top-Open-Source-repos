# aws/aws-imds-packet-analyzer

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-imds-packet-analyzer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:13:49+00:00

## Project purpose

The AWS ImdsPacketAnalyzer is a tool that traces TCP interactions with the EC2 Instance Metadata Service (IMDS). This can assist in identifying the processes making IMDSv1 calls on a host. Traces contain the pid, the argv used to launch the process, and the parent pids up to four levels deep. This information allows you to identify a Process making IMDSv1 calls for further investigation.

## Why this project is used

The AWS ImdsPacketAnalyzer is a tool that traces TCP interactions with the EC2 Instance Metadata Service (IMDS). This can assist in identifying the processes making IMDSv1 calls on a host. Traces contain the pid, the argv used to launch the process, and the parent pids up to four levels deep. This information allows you to identify a Process making IMDSv1 calls for further investigation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/bpf.c, src/imds_snoop.py, activate-tracer-service.sh, deactivate-tracer-service.sh

## Setup and usage

- Usage: BCC requires that the analyzer is run with root permissions. Typically, you can execute the following script and IMDS calls will be logged to the console and to a log file by default (see logging.conf).
- Usage: sudo python3 src/imds_snoop.py

## Limitations and caveats

- Limitations: We are aware of some limitations with the current version of the ImdsPacketAnalyzer. Contributions are welcomed.
- Limitations: - The install-deps.sh script assumes AL2 and internet connectivity
- Limitations: - Althought the ImdsPacketAnalyzer have been run on multiple distributions, it is only tested on AL2 before new commits are pushed.
- Limitations: - ImdsPacketAnalyzer only supports IPv4
- Limitations: - ImdsPacketAnalyzer is intended to be used to identify processes making IMDSv1 calls. There is no guarantee that IMDS calls will be detected. Also be aware that a network can be configured to route other (non-IMDS) traffic to the IMDS ip address. The analyzer is not reliable enough to be used to alarm or audit IMDSv1 calls.
- Limitations: - ImdsPacketAnalyzer has not been tested with production traffic in mind, it is intended to be run as a analysis tool to be removed once the source of IMDSv1 calls have been identified.
- Limitations: - AL2 kernel 4.14 on Graviton (ARM) lack the eBPF features required to determine if a call is IMDSv1 or V2. This is reported as {MISSING PAYLOAD} error. We do not have a workaround for this and do not have a planned fix.

## Evidence and provenance

- README: https://github.com/aws/aws-imds-packet-analyzer/blob/main/README.md
- README SHA: 81d3e96f33992342c37975e6c171f359b50e7c0a
- Manifests: none
- Sampled source files: src/bpf.c, src/imds_snoop.py, activate-tracer-service.sh, deactivate-tracer-service.sh
- Git tree state: captured
- Evidence fingerprint: b81fb0e6d2917293908c5eed75fd8a21014cf18b944dd20907772ea1c4c39ac0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
