# aws/mcp-proxy-for-aws

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/mcp-proxy-for-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:15:00+00:00

## Project purpose

The **MCP Proxy for AWS** package provides two ways to connect AI applications to MCP servers on AWS:

## Why this project is used

AWS MCP Proxy Server

## Core features

- Connect MCP clients like Claude Desktop or Kiro CLI to MCP servers on AWS with IAM credentials: Connect MCP clients like Claude Desktop or Kiro CLI to MCP servers on AWS with IAM credentials
  - Evidence: README.md#Which Feature Should I Use?
- Add MCP servers on AWS to your AI assistant's configuration: Add MCP servers on AWS to your AI assistant's configuration
  - Evidence: README.md#Which Feature Should I Use?
- Use a command-line tool that runs as a bridge between your MCP client and AWS: Use a command-line tool that runs as a bridge between your MCP client and AWS
  - Evidence: README.md#Which Feature Should I Use?
- Build AI agents programmatically using popular frameworks like LangChain, Strands Agents, or LlamaIndex: Build AI agents programmatically using popular frameworks like LangChain, Strands Agents, or LlamaIndex
  - Evidence: README.md#Which Feature Should I Use?
- Integrate AWS IAM-secured MCP servers directly into your Python applications: Integrate AWS IAM-secured MCP servers directly into your Python applications
  - Evidence: README.md#Which Feature Should I Use?
- Have fine-grained control over the MCP session lifecycle in your code: Have fine-grained control over the MCP session lifecycle in your code
  - Evidence: README.md#Which Feature Should I Use?

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: agent-framework, boto3, botocore, fastmcp, httpx2, langchain, langchain-aws, langchain-mcp-adapters, llama-index, llama-index-llms-openai, llama-index-tools-mcp, mcp-proxy-for-aws, python-dotenv
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mcp_proxy_for_aws/cli.py, mcp_proxy_for_aws/server.py, docker-healthcheck.sh, mcp_proxy_for_aws/__init__.py

## Setup and usage

- Installation: For programmatic/library use, install **mcp-proxy-for-aws** — the distribution with loose, co-resolvable dependency ranges. (For CLI/uvx use, install mcp-proxy-for-aws-cli instead, which pins the whole dependency tree — see MCP Proxy.)
- Installation: The client library is included when you install the package:
- Installation: pip install mcp-proxy-for-aws
- Installation: git clone https://github.com/aws/mcp-proxy-for-aws.git

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/mcp-proxy-for-aws/blob/main/README.md
- README SHA: 48ba4cbc669cd139ca32fc9f362f339e3492f87d
- Manifests: Dockerfile, pyproject.toml, packages/proxy/pyproject.toml, examples/mcp-client/agent-framework/pyproject.toml, examples/mcp-client/langchain/pyproject.toml, examples/mcp-client/llamaindex/pyproject.toml
- Sampled source files: mcp_proxy_for_aws/cli.py, mcp_proxy_for_aws/server.py, docker-healthcheck.sh, mcp_proxy_for_aws/__init__.py
- Git tree state: captured
- Evidence fingerprint: 6d76b278cbeb5355831cf9d6c42cee918b0be2236a03f068e8dc0178d0083f1a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
