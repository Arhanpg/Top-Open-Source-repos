# aws/ec2-macos-system-monitor

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/ec2-macos-system-monitor
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:03:43+00:00

## Project purpose

Amazon EC2 System Monitor for macOS is a small agent that runs on every mac1.metal instance to provide on-instance metrics in CloudWatch. Currently the primary use case for this agent is to send CPU utilization metrics. This uses a serial connection attached via the AWS Nitro System and is forwarded to CloudWatch for the instance automatically.

## Why this project is used

Amazon EC2 System Monitor for macOS is the on instance agent that provides basic CloudWatch metrics like CPU Utilization.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/creack/goselect, github.com/go-ole/go-ole, github.com/shirou/gopsutil, github.com/tklauser/go-sysconf, github.com/tklauser/numcpus, github.com/yusufpapurcu/wmi, go.bug.st/serial, golang.org/x/sys
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, lib/ec2macossystemmonitor/cpuutilization.go, lib/ec2macossystemmonitor/logging.go, lib/ec2macossystemmonitor/relayd.go

## Setup and usage

- Usage: The agent is installed and enabled by default for all AMIs vended by AWS. It logs to
- Usage: /var/log/amazon/ec2/system-monitoring.log and can be updated via Homebrew.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/ec2-macos-system-monitor/blob/main/README.md
- README SHA: eaf183de205b8e67a78c2ced811ca572eae395a6
- Manifests: go.mod, Makefile, ci/Makefile
- Sampled source files: main.go, lib/ec2macossystemmonitor/cpuutilization.go, lib/ec2macossystemmonitor/logging.go, lib/ec2macossystemmonitor/relayd.go
- Git tree state: captured
- Evidence fingerprint: 7e7f2c8f0905db1461b289e28d56821d73964936054d11603d3e5a1175036ef3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
