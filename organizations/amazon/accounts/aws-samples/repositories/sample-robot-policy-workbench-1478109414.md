# aws-samples/sample-robot-policy-workbench

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-robot-policy-workbench](https://github.com/aws-samples/sample-robot-policy-workbench)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-robot-policy-workbench/blob/main/README.md)
- README blob SHA: fd5511d0487c10bb9366bce3758f3cd850f3e535
- README bytes captured: 62532
- README truncated at capture limit: False
- Repository ID: 1478109414
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A cloud workbench for robot policies on AWS. Train policies (fine-tune vision-language-action models, reinforcement learning in Isaac Lab, or your own trainer), evaluate them in NVIDIA Isaac Sim or MuJoCo on seeded episodes scored from ground truth, compare them with paired statistics, and turn the episodes into LeRobot datasets to train on again.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:25:15+00:00

### Short excerpt (up to 300 words)

> flowchart TB browser["Operator browser<br/>(Cloudscape An AWS account with **Sign-in:** login is required

### README headings

- Robot Policy Workbench
- Contents
- How it works
- Using the web app
- Deploying
- Prerequisites
- 1. Platform: sign-in, API, web app, data
- 2. GPU fleet: AMI, images, cluster
- 3. Training (optional) and the legged robots' policies
- Users
- Tear down
- Using the API
- → 202 {"runId": "20261110-170345-b3351e", "status": "queued", "mode": "live", ...}
- Your policies and control stacks: rs, components, experiments
- Adding scenes, robots and control stacks
- kinds: scene | robot-wheeled | robot-legged | task | control-stack  (navigation)
- robot-arm | scene-manipulation | task-manipulation | control-stack-arm  (manipulation)
- 2. edit the files it lists (scenes: edit the layout in generate.py, then run it)
- 4. robots and control stacks: try it on a GPU dev box (docker compose)
- LeRobot datasets
- Training models
- Results and artefacts
- Developing on a GPU dev box
- from your machine: ship the working tree via S3 and run a script on the box over SSM (no SSH, no open ports)
- on the box (inside my_script.sh):
- logs: /var/log/robots-sim/{sim,control,runner}.log   artefacts: /tmp/robots-sim/artifacts
- Costs
- Security model
- Troubleshooting
- Limitations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works

> flowchart TB browser["Operator browser<br/>(Cloudscape

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security model

> **Sign-in:** login is required

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,638,101 |
| TypeScript | 314,958 |
| Shell | 78,089 |
| Dockerfile | 27,548 |
| HTML | 352 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- client/pyproject.toml (capture: captured) — dependency clues: boto3, pyyaml, robots-sim-contracts
- contracts/pyproject.toml (capture: captured) — dependency clues: pyyaml
- web/package.json (capture: captured) — dependency clues: @cloudscape-design/chat-components, @cloudscape-design/components, @cloudscape-design/global-styles, @react-three/drei, @react-three/fiber, @types/node, @types/react, @types/react-dom, @types/three, @vitejs/plugin-react, amazon-kinesis-video-streams-webrtc, react, react-dom, three, typescript, vite, vite-plugin-node-polyfills
- images/bridge/Dockerfile (capture: captured)
- images/control/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-12-01T11:49:09Z
- Last pushed: 2026-12-02T15:33:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-robot-policy-workbench)
- [README](https://github.com/aws-samples/sample-robot-policy-workbench/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-robot-policy-workbench/issues)
- [Releases](https://github.com/aws-samples/sample-robot-policy-workbench/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
