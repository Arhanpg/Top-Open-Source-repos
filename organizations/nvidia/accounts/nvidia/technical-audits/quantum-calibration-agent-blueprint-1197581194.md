# NVIDIA/Quantum-Calibration-Agent-Blueprint

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/Quantum-Calibration-Agent-Blueprint
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:17:30+00:00

## Project purpose

Part of NVIDIA Ising. This is a reference agent blueprint for AI-powered quantum device calibration. It provides an intelligent agent interface for discovering, executing, and analyzing quantum calibration experiments with support for automated workflows and vision-based analysis.

## Why this project is used

This is a reference agent blueprint for AI-powered quantum device calibration. It provides an intelligent agent interface for discovering, executing, and analyzing quantum calibration experiments with support for automated workflows and vision-based analysis.

## Core features

- **Interactive TUI**: Rich terminal interface for conversational experiment management: **Interactive TUI**: Rich terminal interface for conversational experiment management
  - Evidence: README.md#Key Features
- **Web UI**: Browser-based chat interface with experiment visualization: **Web UI**: Browser-based chat interface with experiment visualization
  - Evidence: README.md#Key Features
- **CLI Commands**: Direct command-line access to all functionality: **CLI Commands**: Direct command-line access to all functionality
  - Evidence: README.md#Key Features
- **Experiment Scripts**: Write Python experiments with automatic parameter discovery: **Experiment Scripts**: Write Python experiments with automatic parameter discovery
  - Evidence: README.md#Key Features
- **Workflow Engine**: JSON-based workflow definitions with state tracking: **Workflow Engine**: JSON-based workflow definitions with state tracking
  - Evidence: README.md#Key Features
- **VLM Integration**: Analyze plots and experimental data visually: **VLM Integration**: Analyze plots and experimental data visually
  - Evidence: README.md#Key Features
- **History Tracking**: Complete experiment history with SQLite indexing: **History Tracking**: Complete experiment history with SQLite indexing
  - Evidence: README.md#Key Features

## Technology stack

- Languages: TypeScript, Python, JavaScript, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @datadog/browser-rum, @dqbd/tiktoken, @mozilla/readability, @playwright/test, @radix-ui/react-select, @tabler/icons-react, @tailwindcss/typography, @tanstack/react-query, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @trivago/prettier-plugin-sort-imports, @types/dagre, @types/http-proxy, @types/jsdom, @types/node, @types/react, @types/react-dom, @types/react-plotly.js, @types/react-syntax-highlighter, @types/uuid, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, autoprefixer, chart.js, concurrently, dagre, deepagents, deepagents-cli, detect-port, dotenv, endent, eslint, eslint-config-next, eventsource-parser, fastapi, file-saver, form-data, gpt-3-encoder, h5py, html-to-image, http-proxy, httpx, i18next, jest, jest-environment-jsdom, jsdom, jsonwebtoken, jwt-decode, kaleido, langchain-core, langchain-nvidia-ai-endpoints, lodash, lucide-react, next, next-auth, next-i18next, next-runtime-env, node-fetch, plotly, plotly.js, postcss, prettier, prettier-plugin-tailwindcss, python-dotenv, pyyaml, react, react-bootstrap-modal, react-chartjs-2, react-dom, react-force-graph-2d, react-hot-toast, react-i18next, react-markdown, react-plotly.js, react-resizable-panels, react-syntax-highlighter, reactflow, recharts, rehype-mathjax, rehype-raw, remark-gfm, remark-math, remark-unwrap-images, rich, tailwindcss, ts-jest, typer, typescript, uuid, uvicorn, whatwg-fetch, ws
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cli.py, server.py, ui/components/Apparatus/index.ts, ui/components/Buttons/SidebarActionButton/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/Quantum-Calibration-Agent-Blueprint/blob/main/README.md
- README SHA: b22efe3dee55ee451696dd6c167fc9eb845ccf73
- Manifests: pyproject.toml, ui/Dockerfile, ui/package.json
- Sampled source files: cli.py, server.py, ui/components/Apparatus/index.ts, ui/components/Buttons/SidebarActionButton/index.ts
- Git tree state: captured
- Evidence fingerprint: 81eb7a90088daa882211994a6a04f21648b3bb22c3224734e6f2ba4c55c170bc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
