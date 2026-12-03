---
repository: nexu-io/openmotion
url: https://github.com/nexu-io/openmotion
category: ai-coding-software-engineering
subcategory: workflow-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, root LICENSE and Cloud MCP description inspected
---

# nexu-io/openmotion

**GitHub:** [https://github.com/nexu-io/openmotion](https://github.com/nexu-io/openmotion)  
**Category:** AI coding and software engineering / agentic media-production workflows  
**Default branch:** `main`  
**Audit status:** Manual static review of the video studio, TypeScript/Node workspace, agent-skill installation and license. No model provider, cloud MCP endpoint, media worker or desktop build was executed.

## Technology stack

- **Runtime:** Node.js 22.18+ in the root package manifest.
- **Application:** TypeScript/JavaScript full-stack monorepo with API entrypoints, media/render workers, Studio UI, desktop shell, integrations and template libraries.
- **Execution:** Node's experimental TypeScript stripping is used by several source/test scripts; Vite and TypeScript build the Studio and supporting packages.
- **Agent integration:** Agent Skills package plus a Cloud MCP endpoint; README describes OAuth 2.1 for connecting the hosted MCP service to local agent clients.
- **Media outputs:** HTML-based video projects rendered to MP4, with image, video, music and voice model/provider integrations described in the README.
- **License:** Apache-2.0.

## Core features

- Agentic video studio for recreating reference videos and social clips with a user's brand kit and copy.
- Uses an agent to analyze the reference, rebuild shots/transitions and generate missing assets.
- Provides Studio timeline editing and MP4 rendering from the same project.
- Introduces `Motion.md`, a Markdown format for expressing shot order, timing and transitions.
- Supports BYOA (bring your own agent) and BYOK (bring your own keys), with README examples for Claude Code, Codex and WorkBuddy.
- Provides templates and desktop/ChatGPT marketplace integrations.
- README describes a separate OpenDesign desktop client as a cloud-first desktop shell with local Agent MCP auto-connection.

## Why and how it is useful

OpenMotion is useful for developers and creators who want to coordinate a multi-step video production process through coding agents and editable, code-based media projects. It combines reference analysis, asset generation, timeline editing and rendering instead of treating each step as a disconnected media tool. It can also act as an agent-driven workflow component through its skill and MCP interface.

## Evidence and verification status

- [Upstream README](https://github.com/nexu-io/openmotion/blob/main/README.md)
- [Root package.json](https://github.com/nexu-io/openmotion/blob/main/package.json)
- [LICENSE](https://github.com/nexu-io/openmotion/blob/main/LICENSE)
- Verified: Node requirement, runtime/build/test scripts, media/render worker structure, Agent Skill/MCP connection description and Apache-2.0 license.
- **Local/cloud boundary:** The README supports local-agent and bring-your-own-key workflows, but the hosted Cloud MCP endpoint is reached using OAuth 2.1 and the desktop client is described as cloud-first. Do not characterize every component as fully offline or locally executed.
- **External-service caveat:** Image/video/music/voice generation depends on the selected model/provider, account, API access and terms. Costs and data-handling vary by provider.
- Not verified: video reconstruction fidelity, model availability, cloud MCP reliability, desktop packaging, worker scalability, privacy/security or rendering performance.
