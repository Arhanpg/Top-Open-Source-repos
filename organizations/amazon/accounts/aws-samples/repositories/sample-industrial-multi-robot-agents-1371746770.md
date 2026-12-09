# aws-samples/sample-industrial-multi-robot-agents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-industrial-multi-robot-agents](https://github.com/aws-samples/sample-industrial-multi-robot-agents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-industrial-multi-robot-agents/blob/main/README.md)
- README blob SHA: ed1a0eb3ecc4eeb05b4537c2afbafbf25c3588b1
- README bytes captured: 28693
- README truncated at capture limit: False
- Repository ID: 1371746770
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Umarell: The Multi Robot Agentic Planning Framework

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:50:28+00:00

### Short excerpt (up to 300 words)

> Given a **cell** (robots Everything runs through the external caller / dashboard **Docker** + **Docker Compose

### README headings

- multi_robots_agents
- What it does
- Architecture at a glance
- Several planners
- Who owns the cell's data
- Watching a run
- Seeing how good a plan is
- Prerequisites
- Install & start
- 1. Generate the cell-specific compose file (.generated_compose.yml)
- 2. Build the images (first time, or after changing docker/ or requirements)
- 3. Start the full stack for a cell (attached; Ctrl-C to stop)
- …or detached (background):
- …with the RViz web viewer (http://localhost:6080/vnc.html):
- …trajectory planning only — planner + orchestrator, no ROS/DDS, no dashboard,
- no robots. Plans are calculated and read over A2A/MCP, not executed:
- …execution only — cell controller (executor + collision supervisor), every
- robot agent / robot controller, and the dashboard on :8888 (add RVIZ=1 for
- the viewer). The dashboard and viewer reach the planner at
- TRAJECTORY_AGENT_HOST, which defaults to ORCHESTRATOR_HOST:
- …planning and execution on two machines. Each side is told where the other is
- (the orchestrator reaches the cell controller on :8892; the cell controller
- reads plans and cell config from the orchestrator on :8893). Both machines need
- the cell directory for the robot/fixture meshes:
- planning machine (10.0.0.4):
- execution machine (10.0.0.5):
- 4. Check everything is healthy
- 5. Open the dashboard
- http://localhost:8888
- Running on an external Zenoh broker

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> Given a **cell** (robots

### Getting started and usage: Install & start

> Everything runs through the

### Architecture and design: Architecture at a glance

> external caller / dashboard

### Technology and requirements: Prerequisites

> **Docker** + **Docker Compose

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,222,274 |
| Makefile | 44,876 |
| Shell | 2,987 |
| Dockerfile | 2,885 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured)
- docker/Dockerfile (capture: captured)
- docker/requirements.txt (capture: captured) — dependency clues: boto3, flask, flask-socketio, httpx, langchain, langchain-aws, langchain-community, langchain-core, langchain-mcp-adapters, langgraph, mcp, numba, numpy, pyyaml, rerun-sdk, rich, scipy, toppra, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-12-02T00:22:18Z
- Last pushed: 2026-11-18T10:43:48Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-industrial-multi-robot-agents)
- [README](https://github.com/aws-samples/sample-industrial-multi-robot-agents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-industrial-multi-robot-agents/issues)
- [Releases](https://github.com/aws-samples/sample-industrial-multi-robot-agents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
