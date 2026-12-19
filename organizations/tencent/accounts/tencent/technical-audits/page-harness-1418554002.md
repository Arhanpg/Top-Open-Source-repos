# Tencent/page-harness

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/page-harness
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:34:43+00:00

## Project purpose

https://github.com/user-attachments/assets/113f12e7-c287-45d2-9f27-cb9158c539b2

## Why this project is used

Co-design review for any live web page. One-click deploy.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Vue, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @deepseek-ai/cordis, @deepseek-ai/dsh-tools, @deepseek-ai/schemastery, @eslint/js, @fontsource-variable/inter, @fontsource-variable/jetbrains-mono, @modelcontextprotocol/sdk, @page-agent/page-controller, @playwright/test, @types/node, @types/ws, @vitejs/plugin-vue, dompurify, eslint, eslint-plugin-vue, happy-dom, html2canvas, jspdf, marked, page-harness, react, shiki, tsup, typescript, typescript-eslint, vite, vitest, vue, vue-eslint-parser, vue-tsc, ws, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/agents/index.ts, src/cli/index.ts, src/server/app.ts, client/live-overlay/index.ts

## Setup and usage

- Quick start: One line. Point it at your dev server:
- Quick start: npx page-harness http://localhost:5173 --project ./my-app
- Quick start: npx page-harness http://localhost:5173 --share # team review: invite link for teammates
- Quick start: npx page-harness --no-agent http://localhost:5173 # review only: Pick and Notes, no agent CLI
- Quick start: npx page-harness # no URL: home page with a bookmarklet
- Quick start: Open **http://127.0.0.1:17990**. That is your app as usual, plus a dock in the bottom-right corner.
- Quick start: - Needs **Node.js 20.11+** and at least one signed-in agent CLI on PATH (see below).
- Quick start: - The target can be a bare port (3000), host:port or a full URL. HMR (Vite, webpack, Next.js…) keeps working through the proxy.

## Limitations and caveats

- Security model: There is no login: it is a local developer tool and binds to 127.0.0.1 by default. Internally every surface is locked down:
- Security model: - **Two origins.** Your app (and any script on it) runs on the app port; the panel, API and agent endpoints are on the control port, so page scripts cannot read them.
- Security model: - **Owner and reviewers.** Without --share only this machine can connect and everything behaves as one user. With --share, the owner session is only issued to loopback requests; other machines need the invite link, which sets signed (HMAC) reviewer cookies for the panel and the app port; without them both ports answer 403. Reviewers are limited to 
- Security model: - **Session cookie.** The panel gets an HttpOnly, SameSite=Strict cookie scoped to /__ph; the cookie is stripped before requests are forwarded to your dev server.
- Security model: - **API.** Reads require a same-origin Sec-Fetch-Site; writes require a matching Origin plus a custom X-PH header. The WebSocket checks the cookie and Origin. The bookmarklet is the exception: cross-origin review reads and writes need the per-run X-PH-Token, and the response reflects that page's Origin (never *). GET /__ph/api/review stays callable
- Security model: - **MCP.** Every agent turn gets its own bearer token (passed through an environment variable or a private temp file, never on the command line) that is revoked when the turn ends. Browser requests to the MCP endpoint are rejected.
- Security model: - **Host allow-list.** Requests with unexpected Host headers get 421 (DNS rebinding). Add names with --allow-host if you expose it on a LAN.
- Security model: - **Framing.** The panel may only be framed by the app origin; the history page cannot be framed at all.

## Evidence and provenance

- README: https://github.com/Tencent/page-harness/blob/main/README.md
- README SHA: 9903ecea6f112c49744f18d6048109d1ebd005c6
- Manifests: package.json, dsh-plugin/package.json
- Sampled source files: src/agents/index.ts, src/cli/index.ts, src/server/app.ts, client/live-overlay/index.ts
- Git tree state: captured
- Evidence fingerprint: 3f331f54ae93217f4f87557e0ea4a0839c3d2ba0d1f1dfe668df06917fbd9a06

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
