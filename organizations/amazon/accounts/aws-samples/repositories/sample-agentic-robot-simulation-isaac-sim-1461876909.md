# aws-samples/sample-agentic-robot-simulation-isaac-sim

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-robot-simulation-isaac-sim](https://github.com/aws-samples/sample-agentic-robot-simulation-isaac-sim)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-robot-simulation-isaac-sim/blob/main/README.md)
- README blob SHA: 6d23014f5d5f94efec6ead1c5561a56e320e212a
- README bytes captured: 93038
- README truncated at capture limit: False
- Repository ID: 1461876909
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample demonstrates how to build AI agents on Amazon Bedrock that plan and run robot missions in NVIDIA Isaac Sim on Amazon EC2. Agents command a simulated robot over ROS 2 through deterministic safety gates and operator confirmation. The first scenario is a confined-space gas inspection. Simulation only: it refuses to command a real robot.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:30:34+00:00

### Short excerpt (up to 300 words)

> For the presenter, from **Scope of the claims**

### README headings

- Agentic robot simulation with NVIDIA Isaac Sim: confined-space entry scenario
- What this is
- Contents
- Start here
- How it fits together
- Repository layout
- `sim/` — the simulated robot, tank and gas
- `agent/` — the operator agent, mission logic and safety guard
- `hud/` — the presenter dashboard
- `host/` — scripts that run on the EC2 host
- `scripts/` — scripts that run on the Mac
- `tools/` — rehearsal and evidence helpers
- `tests/` — unit tests
- `docs/` — documentation
- `docs/evidence/` — the proof behind the numbers
- The demo storyline
- Quick start
- 0. Mac: point the scripts at the sim host
- 1. Mac: start the instance (and stop it again in step 11: it bills while running)
- 2. Mac: deploy, only if the repo changed (~1 min, SHA-256 checked)
- 3. Mac, terminal 1: DCV desktop tunnel. It prints how to read the password.
- 4. Mac, terminal 2: host shell A, as your own OS account (Run As; set up once per
- account in docs/iam/README.md). The agent refuses a shared login such as ssm-user.
- Host, shell A, once per host: keep DCV on loopback, prepare the console desktop
- (both are opt-in and reversible; see docs/RUNBOOK.md, step 0)
- Host, shell A, after every boot: only root and the agent reach the instance
- metadata service (every launch below refuses until this is in place)
- Host, shell A, once per host, optional: power off after 60 idle minutes (check the
- shutdown behaviour first, and deploy the cost guardrails: docs/RUNBOOK.md, step 0)
- 5. Host, shell A: if agent/ changed in step 2, rebuild the agent image

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> For the presenter, from

### Limitations and security: Known limitations and honest caveats

> **Scope of the claims**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,049,380 |
| Shell | 169,767 |
| JavaScript | 64,331 |
| CSS | 24,772 |
| Dockerfile | 9,005 |
| HTML | 7,589 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: boto3, mcp, strands-agents
- hud/Dockerfile (capture: captured)
- hud/requirements.txt (capture: captured) — dependency clues: fastapi, pillow, uvicorn, websockets

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-17T19:43:06Z
- Last pushed: 2026-11-24T12:55:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-robot-simulation-isaac-sim)
- [README](https://github.com/aws-samples/sample-agentic-robot-simulation-isaac-sim/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-robot-simulation-isaac-sim/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-robot-simulation-isaac-sim/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
