# aws-samples/sample-vla-mobile-manipulation-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-vla-mobile-manipulation-on-aws](https://github.com/aws-samples/sample-vla-mobile-manipulation-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-vla-mobile-manipulation-on-aws/blob/main/README.md)
- README blob SHA: 8d203f950c8c712cc66f97ec03a1e75af2b187d7
- README bytes captured: 11307
- README truncated at capture limit: False
- Repository ID: 1332763407
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Bring-your-own VLA robot learning on AWS: custom task spec, teleop data collection, Bedrock annotation, openpi/OpenVLA-OFT fine-tuning on EC2, rolling-window evaluation, and phase-routed multi-model deployment for a quadruped + 6-DoF arm

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:25:15+00:00

### Short excerpt (up to 300 words)

> An AWS account with See CONTRIBUTING for more

### README headings

- Bring Your Own Robot: Building a Fully Custom VLA Stack on AWS
- How this differs from other AWS samples
- What you get
- Prerequisites
- Bring your own task in 3 steps
- Quick start
- 1. Collect demonstrations (on the robot's Jetson)
- Keyboard: WASD = drive base · 1/2/3/4 = phase tag (NAV1/MANIP1/NAV2/MANIP2) · r = record
- 2. Annotate with Amazon Bedrock
- Uses the Bedrock Converse API with a forced tool-use enum {red, green, yellow, purple};
- add --backend anthropic to use the Anthropic API instead.
- 3. Build the dataset and train on EC2
- Register configs from train/openpi_config.py in your openpi fork, then:
- 4. Evaluate checkpoints
- Reports mean / k=0 / k=last EE error per checkpoint — read all three:
- short-term precision and long-horizon drift are different capabilities.
- 5. Serve and run the robot
- On each EC2 GPU instance (one model per instance):
- On the Jetson — phase-routed client (NAV → v30, MANIP1 → v34):
- Safety
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 406,097 |
| Shell | 17,347 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, h5py, numpy, opencv-python

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 1
- Last updated: 2026-10-19T13:15:48Z
- Last pushed: 2026-08-13T06:28:42Z
- Topics: amazon-bedrock, fine-tuning, physical-ai, robotics, vla

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-vla-mobile-manipulation-on-aws)
- [README](https://github.com/aws-samples/sample-vla-mobile-manipulation-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-vla-mobile-manipulation-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-vla-mobile-manipulation-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
