---
repository: kestra-io/kestra
url: https://github.com/kestra-io/kestra
category: ai-automation-workflows
subcategory: workflow-orchestration
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gradle project settings/build configuration and Apache-2.0 LICENSE inspected
---

# kestra-io/kestra

**GitHub:** [https://github.com/kestra-io/kestra](https://github.com/kestra-io/kestra)  
**Category:** AI automation and workflow systems / event-driven orchestration  
**Default branch:** `develop`  
**Audit status:** Manual static review of the workflow model, Java/Gradle project structure, plugin ecosystem and license. No Kestra cluster or flow was deployed.

## Technology stack

- **Language/runtime:** Java; root Gradle build configures Java 25 toolchains in the inspected source snapshot.
- **Framework/build:** Gradle multi-module project with Micronaut plugins and a Java application entry point.
- **Core components:** CLI, core engine, scheduler, executor, worker, worker controller, queue, JDBC storage, webserver and UI.
- **Workflow definition:** Declarative YAML, with UI/no-code editor, code editor and Git integration.
- **Extensibility:** Plugin ecosystem for databases, cloud storage, APIs and scripts in multiple languages.
- **AI integration:** AI Copilot, AI agent and RAG task types, agent skills and an MCP server that exposes flows as tools.
- **License:** Apache-2.0.

## Core features

- Orchestrates scheduled and event-driven workflows using declarative YAML.
- Offers a no-code editor, YAML editor and AI Copilot that all edit the same workflow representation.
- Supports event triggers, scheduling, retries, task dependencies and distributed workers.
- Integrates with databases, storage, cloud services, APIs and scripts in different languages.
- Includes first-class AI agent and RAG task types, plus an MCP server to make workflows available to MCP-compatible agents.
- Uses workers communicating with the control plane over gRPC; README describes multi-region worker deployment.

## Why and how it is useful

Kestra is useful for data, AI and infrastructure workflows that need to mix schedules, external events and multi-language tasks within one orchestration system. The declarative workflow representation is suitable for version control and review, while the UI, Copilot and MCP integration support both human and agent-driven workflow authoring.

## Evidence and verification status

- [Upstream README](https://github.com/kestra-io/kestra/blob/develop/README.md)
- [Gradle project settings](https://github.com/kestra-io/kestra/blob/develop/settings.gradle)
- [Gradle root build](https://github.com/kestra-io/kestra/blob/develop/build.gradle)
- [LICENSE](https://github.com/kestra-io/kestra/blob/develop/LICENSE)
- Verified: current architecture, project modules, Java 25 toolchain, YAML/UI authoring, plugin and AI/MCP capabilities, Apache-2.0 license.
- **Version caveat:** The reviewed default branch is `develop`; its Java toolchain and functionality should not be assumed to match every released version. Use the release-specific installation guide and compatibility matrix.
- **Operational caveat:** Production execution requires planning for control-plane availability, worker capacity, queue/database storage, secrets, plugin isolation and versioned workflow deployment.
- Not verified: multi-region execution, throughput, HA/fault-tolerance behavior, plugin compatibility, agent task quality or production deployment.
