# awslabs/Log-Analyzer-with-MCP

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/Log-Analyzer-with-MCP
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:01:37+00:00

## Project purpose

A Model Context Protocol (MCP) server that provides AI assistants access to AWS CloudWatch Logs for analysis, searching, and correlation.

## Why this project is used

A Model Context Protocol (MCP) server that provides AI assistants access to AWS CloudWatch Logs for analysis, searching, and correlation

## Core features

- Browse and search CloudWatch Log Groups: Browse and search CloudWatch Log Groups
  - Evidence: README.md#✨ Features
- Search logs using CloudWatch Logs Insights query syntax: Search logs using CloudWatch Logs Insights query syntax
  - Evidence: README.md#✨ Features
- Generate log summaries and identify error patterns: Generate log summaries and identify error patterns
  - Evidence: README.md#✨ Features
- Correlate logs across multiple AWS services: Correlate logs across multiple AWS services
  - Evidence: README.md#✨ Features
- AI-optimized tools for assistants like Claude: AI-optimized tools for assistants like Claude
  - Evidence: README.md#✨ Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, mcp, python-dateutil
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cw_mcp_server/server.py, src/client.py, src/cw_mcp_server/__init__.py, src/cw_mcp_server/resources/__init__.py

## Setup and usage

- 🚦 Quick Start: 1. Make sure to have configured your AWS credentials as described here
- 🚦 Quick Start: 2. Update your claude_desktop_config.json file with the proper configuration outlined in the AI integration guide
- 🚦 Quick Start: 3. Open Claude for Desktop and start chatting!
- 🚦 Quick Start: For more examples and advanced usage, see the detailed usage guide.

## Limitations and caveats

- 🔒 Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/Log-Analyzer-with-MCP/blob/main/README.md
- README SHA: 59cd5241fda3c36a1a5e24bd639095eace288b69
- Manifests: pyproject.toml
- Sampled source files: src/cw_mcp_server/server.py, src/client.py
- Git tree state: captured
- Evidence fingerprint: cb6072c345f082ddeaa3a3edc09c17bdaf71f0e55e118aa700827f4f32a88bf7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
