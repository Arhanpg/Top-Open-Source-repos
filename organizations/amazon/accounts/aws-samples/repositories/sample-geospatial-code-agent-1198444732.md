# aws-samples/sample-geospatial-code-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-geospatial-code-agent](https://github.com/aws-samples/sample-geospatial-code-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-geospatial-code-agent/blob/main/README.md)
- README blob SHA: bde3bc4c315d480c608d30d10199fb4fa962b0ea
- README bytes captured: 38946
- README truncated at capture limit: False
- Repository ID: 1198444732
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An AI-powered geospatial analysis agent that enables natural language interaction with satellite imagery. Users draw a polygon on a map, ask a question, and the agent autonomously writes and executes Python code to fetch satellite data, run analyses, and return results — including images, statistics, and map overlays.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T04:33:13+00:00

### Short excerpt (up to 300 words)

> The agent is hosted See CONTRIBUTING for more

### README headings

- Geospatial Agent
- Table of Contents
- Architecture
- Capabilities
- Satellite Data Sources
- Spectral Index Analysis
- Change Detection
- Area of Interest (AOI) and Geocoding
- Scene Quality and Cloud Filtering
- Area Statistics, Environmental Impact and Export
- Object Detection and High-Resolution Imagery
- Additional Analysis
- The Coding Agent
- Coding Agent vs. Tool Agent
- AgentCore
- The Python Environment
- Restricted Python Interpreter
- Code Documentation
- Supported LLM Models
- Geospatial Library
- Satellite Data Retrieval
- Spectral Index Analysis
- Additional Modules
- User Interface
- Infrastructure
- VPC Stack
- AgentCore Stack
- Web Application Stack
- Deployment
- Post-Deployment: Create a User

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The agent is hosted

### Limitations and security: Reporting security issues

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 231,126 |
| TypeScript | 122,424 |
| Shell | 4,524 |
| Dockerfile | 2,382 |
| JavaScript | 978 |
| HTML | 633 |
| CSS | 366 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, geopandas, httpx, jinja2, matplotlib, numpy, osmnx, pandas, pillow, plotly, pycocotools, pyproj, pystac, pystac_client, rasterio, rio_tiler, rioxarray, scipy
- infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs
- user-interface/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-cognito-identity-provider, @cloudscape-design/components, @cloudscape-design/global-styles, @geomatico/maplibre-cog-protocol, @mapbox/mapbox-gl-draw, @playwright/test, @types/mapbox__mapbox-gl-draw, @types/node, @types/react, @types/react-dom, @types/react-syntax-highlighter, @types/uuid, @vitejs/plugin-react, aws-amplify, maplibre-gl, plotly.js, react, react-dom, react-markdown
- infrastructure/sagemaker/falcon-perception/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 16
- Forks at capture: 4
- Last updated: 2026-12-11T09:09:04Z
- Last pushed: 2026-12-10T10:56:42Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-geospatial-code-agent)
- [README](https://github.com/aws-samples/sample-geospatial-code-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-geospatial-code-agent/issues)
- [Releases](https://github.com/aws-samples/sample-geospatial-code-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
