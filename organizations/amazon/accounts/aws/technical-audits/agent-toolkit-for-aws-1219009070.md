# aws/agent-toolkit-for-aws

- Company: Amazon Web Services
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/agent-toolkit-for-aws
- Default branch inspected: main
- Repository ID: 1219009070
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package configuration and selected relevant implementation files inspected; no build, tests, device/runtime integration, cloud operation or deployment executed.
- Confidence: high for README/source-described features; medium for environment/dependency interpretation.

## Project purpose

Agent Toolkit for AWS is a marketplace and distribution repository for AI coding-agent plugins, reusable agent skills, MCP server configurations and AWS guidance/rules. It integrates with coding agents such as Claude Code, Codex, Cursor, Devin, Kiro and others rather than acting as a standalone AWS service runtime.

## Why this project is used

Developers use the toolkit to extend coding agents with AWS-specific knowledge, documentation retrieval, service-operation tools, infrastructure and deployment guidance, AI-agent lifecycle skills, analytics workflows and operational/security practices.

## Core features

- **Plugin marketplace:** The repository's marketplace manifest registers installable plugins including aws-core, aws-agents, aws-data-analytics, aws-agents-for-devsecops, aws-continuum, aws-context and aws-startup-advisor.
- **AWS core service skills:** aws-core packages skills for AWS SDKs, IAM, Bedrock, CDK/CloudFormation, serverless, containers, storage, databases, networking, observability, billing, security and Well-Architected reviews.
- **AWS MCP Server configuration:** The aws-core MCP configuration connects a local stdio proxy to the managed AWS MCP Server, exposing AWS documentation search, skill retrieval, authenticated AWS service calls and sandboxed script execution as described in the plugin README.
- **AI agent lifecycle skills:** aws-agents provides skill workflows for starting, building, connecting, deploying, debugging, optimizing, hardening and enabling payment capabilities for agents built on Amazon Bedrock AgentCore.
- **Framework and tool guidance:** The agent skills document frameworks such as Strands, LangGraph, Google ADK and OpenAI Agents, plus Gateway/MCP tool connections, memory, multi-agent/A2A orchestration and Cedar policies.
- **Data engineering and analytics skills:** aws-data-analytics documents S3 Tables/Iceberg data lakes, Glue catalog/data ingestion, Athena, SageMaker Catalog governance, S3 Vectors, OpenSearch, Redshift, MWAA/Airflow, MSK/Kafka, Flink and Spark troubleshooting.
- **Specialized operational/security plugins:** Other marketplace plugins provide DevSecOps investigation/UAT/security workflows, AWS Continuum lifecycle risk workflows, startup architecture/cost/security guidance and AWS-context support.
- **Rules and coding-agent integrations:** The repository includes reusable AWS rules and plugin metadata/configuration for supported agent clients such as Claude Code, Codex, Cursor and Devin.

## Technology stack

- Languages: Markdown/Agent Skill files, JSON plugin/marketplace/MCP configuration, Shell, Python (embedded scripts and skill dependencies), TypeScript/JavaScript and Go in supporting tooling or examples
- Frameworks/libraries: Model Context Protocol (MCP); Claude Code plugin format; Codex plugin marketplace; Cursor team marketplace; Devin plugins; Amazon Bedrock AgentCore guidance; Strands and LangGraph (documented agent frameworks)
- Dependencies: mcp-proxy-for-aws-cli 2.0.0 for aws-core MCP stdio proxy, Plugin-specific Python/node/Go dependencies vary by skill and fixture; there is no single root application dependency set
- Build/package tools: Plugin marketplace JSON manifests; Skill Markdown/reference files; npm package tooling in selected scripts; uvx for the AWS MCP proxy
- Runtimes: Coding-agent host applications; Python 3.11+ and Node.js 20+ prerequisites for the aws-agents AgentCore CLI skills; AgentCore CLI >=0.9.0 for aws-agents get-started workflow
- Databases/storage: Not established / not applicable
- Infrastructure: Managed AWS MCP Server endpoint; AWS CLI / configured AWS credentials for authenticated service calls; Amazon Bedrock AgentCore and AWS service APIs as documented by skills
- Platforms: Claude Code; Codex; Cursor; Devin; Kiro and other compatible coding-agent clients listed by the README

## Setup and usage

- Use the README's `aws configure agent-toolkit` path for the AWS CLI integration, or add the repository marketplace and install the required plugin in the supported coding agent.
- For Claude Code, the README documents commands such as `/plugin install aws-core@claude-plugins-official` and `/plugin install aws-agents@claude-plugins-official`; Codex and Cursor have separate marketplace installation flows.
- aws-core uses an MCP stdio proxy (`uvx mcp-proxy-for-aws-cli==2.0.0`) to connect to the managed AWS MCP server; authenticated service operations require the user's configured AWS identity and permissions.
- aws-agents requires Node.js 20+, Python 3.11+, AWS CLI credentials and AgentCore CLI v0.9.0+ for the documented scaffolding workflow.
- Choose plugin/skills by task; individual skills include their own prerequisites, AWS service requirements and setup references. The repository does not define one global application build or a single universal plugin runtime.
- README, marketplace and plugin manifests, aws-core MCP configuration, aws-core/aws-agents/aws-data-analytics plugin READMEs and agents-get-started SKILL.md were inspected; no plugin was installed, MCP server invoked or AWS resource operation executed.

## Limitations and caveats

- This repository primarily distributes agent instructions, plugin metadata and MCP configuration; it is not itself the managed AWS MCP server or a complete AWS control plane.
- Some functionality requires a compatible coding-agent host, installed plugin, AWS CLI credentials, service permissions, network connectivity and potentially separate AWS service enablement/billing.
- The aws-core MCP configuration points to a managed remote AWS endpoint through a local proxy; remote server functionality is not contained in this source repository.
- The AgentCore lifecycle skills and data/security workflows are guidance and integration workflows; their presence does not mean an agent has been deployed or an AWS account has been assessed.
- Dependencies/runtime requirements are plugin- and skill-specific; do not interpret a nested requirements.txt or fixture as the repository-wide runtime.
- No plugin installation, MCP connection, AWS API operation, agent deployment, security scan or infrastructure change was performed.

## Evidence and provenance

- Upstream README: https://github.com/aws/agent-toolkit-for-aws/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `ccd48d4cf8f9a397039a464b728b4045f45f453c`
- Primary build/package documentation: .claude-plugin/marketplace.json, plugins/aws-core/plugin.json, plugins/aws-core/mcp.json, plugins/aws-agents/plugin.json, plugins/aws-data-analytics/plugin.json
- Selected implementation/documentation files inspected: README.md,  .claude-plugin/marketplace.json, plugins/aws-core/README.md, plugins/aws-core/plugin.json, plugins/aws-core/mcp.json, plugins/aws-agents/README.md, plugins/aws-agents/plugin.json, plugins/aws-agents/skills/agents-get-started/SKILL.md, plugins/aws-data-analytics/README.md, rules/aws-starter-rules.md
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual documentation/manifest/selected-source review, not an exhaustive source-code, build, test, runtime, security, deployment or performance audit.
