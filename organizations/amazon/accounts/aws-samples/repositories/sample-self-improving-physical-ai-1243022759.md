# aws-samples/sample-self-improving-physical-AI

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-self-improving-physical-AI](https://github.com/aws-samples/sample-self-improving-physical-AI)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-self-improving-physical-AI/blob/main/README.md)
- README blob SHA: e42f3bb8ff42ace388fe4950947db56e541ea75e
- README bytes captured: 13393
- README truncated at capture limit: False
- Repository ID: 1243022759
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-21T00:57:46+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/aws-samples/sample-self-improving-physical-AI.git cd

### README headings

- Robot Agent Platform with Iterative Learning
- Architecture
- Robots
- Agent Layer
- Demo: Kitchen Orange Picking (Simulation)
- 1. Download scene assets
- 2. Run interactive streaming
- 3. Connect: NVIDIA Streaming Client → localhost
- USDCraft Asset Generation Skill
- Demo: IoT Robot Control (Physical)
- 1. Provision IoT device
- 2. Deploy device code
- 3. Start agent
- 4. Open http://localhost:8000 and chat
- "Turn on headlights", "Take a photo", "Navigate to the orange"
- Project Structure
- AWS Services Used
- Articraft MCP Server (3D Asset Generation & Search)
- Tools
- Cosmos 3 World Model (World Simulation)
- Two Runtime Surfaces
- Integration with Self-Improving Loop
- Deploy on EC2 (NIM Container)
- Deploy CloudFormation stack
- Or run directly with Docker
- Test
- Health check
- Generate robot simulation video
- Quick Start
- Search for assets

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites: Docker, NVIDIA GPU driver 550+, nvidia-container-toolkit

> git clone https://github.com/aws-samples/sample-self-improving-physical-AI.git cd

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,268,203 |
| Shell | 35,358 |
| HTML | 10,925 |
| Dockerfile | 441 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/bedrock-converse/requirements.txt (capture: captured) — dependency clues: awsiotsdk, boto3, fastapi, hypothesis, moto, pytest, pytest-asyncio, strands-agents, strands-agents-tools, uvicorn
- agent/mcp-articraft/Dockerfile (capture: captured)
- agent/mcp-articraft/server/pyproject.toml (capture: captured) — dependency clues: articraft, boto3, fastmcp, mcp
- example/xgo2/components/xgo2-vision-navigation/src/requirements.txt (capture: captured) — dependency clues: Pillow, awsiotsdk, boto3, numpy

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 2
- Last updated: 2026-12-08T00:53:26Z
- Last pushed: 2026-12-14T01:07:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-self-improving-physical-AI)
- [README](https://github.com/aws-samples/sample-self-improving-physical-AI/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-self-improving-physical-AI/issues)
- [Releases](https://github.com/aws-samples/sample-self-improving-physical-AI/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
