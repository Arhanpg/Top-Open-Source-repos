# google-gemini/gemini-managed-agents-workshop

- Company: Alphabet (Google)
- Account: google-gemini
- Repository: https://github.com/google-gemini/gemini-managed-agents-workshop
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:10:37+00:00

## Project purpose

40-minute hands-on workshop for AIE Code Summit. Start from this barebone starter (main branch) and pair with your coding agent to build a stateful GitHub Pull Request Reviewer using Gemini Managed Agents (antigravity-preview-09-2026 + gemini-4-carbon), Custom Agents and Skills (agents.create), GitHub OAuth with the write-only Credentials Vault (credentials.create), and Remote GitHub MCP (mcp_server).

## Why this project is used

AIE Code Summit 40-min Hands-On Workshop: Build a GitHub PR Reviewer with Gemini Managed Agents, Skills, Credentials API, and Remote MCP

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HTML, TypeScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @fontsource-variable/google-sans-flex, @google/genai, @types/bun, @types/express, @types/express-session, @types/react, @types/react-dom, @vitejs/plugin-react, csrf-sync, express, express-rate-limit, express-session, helmet, memorystore, react, react-dom, react-markdown, remark-gfm, typescript, vite
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: server/app.ts, server/index.ts, server/auth.ts, server/chat.ts

## Setup and usage

- Quickstart: 1. Copy .env.example to .env and add your keys:
- Quickstart: - GEMINI_API_KEY: Gemini API key from Google AI Studio.
- Quickstart: - GITHUB_CLIENT_ID and GITHUB_CLIENT_SECRET: GitHub OAuth App (https://github.com/settings/developers, callback URL http://localhost:3000/auth/github/callback).
- Quickstart: 2. Install dependencies and start the starter server:
- Quickstart: 3. Open http://localhost:3000/slides for the workshop deck and http://localhost:3000 for the web UI. Open your coding agent (Antigravity, Claude Code, Cursor, Gemini CLI, or Codex) in this directory and paste each prompt from PROMPTS.md (AGENTS.md and .agents/skills/gemini-managed-agents/SKILL.md give your coding agent full SDK context).

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google-gemini/gemini-managed-agents-workshop/blob/main/README.md
- README SHA: 174f2741c1307088af6d201a95356daf479707db
- Manifests: package.json
- Sampled source files: server/app.ts, server/index.ts, server/auth.ts, server/chat.ts
- Git tree state: captured
- Evidence fingerprint: 32c75e60680d0d890c76a55523c63c8fe1ecfba962b19c001a8603ca2058f221

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
