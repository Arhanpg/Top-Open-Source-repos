---
repository: walidboulanouar/freefall
url: https://github.com/walidboulanouar/freefall
category: ai-agents-agentic-systems
subcategory: agent-platforms
discovery_date: 2026-12-18
audit_status: batch2_verified
audit_date: 2026-12-18
verification_scope: Current README, MIT LICENSE, SECURITY.md, Python project manifest, live-agent and command-executor modules inspected
---

# walidboulanouar/freefall

**GitHub:** [https://github.com/walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)  
**Category:** AI agents and agentic systems / voice-and-screen computer-use agents  
**Default branch:** `main`  
**Repository metadata at review:** 28,377 stars; MIT licence; latest push 2026-12-18.  
**Audit status:** New discovery; manual static review of the multimodal agent, action executor and privacy/security documentation. No desktop app was installed and no real input was injected.

## Technology stack

- Python 3.11+ package with exact-pinned runtime dependencies in pyproject.toml.
- macOS native application and accessibility/screen-capture integration; Windows/Linux app and CLI paths are marked preview in the README.
- Multiple planner/live model backends, including OpenAI, Anthropic, Gemini, OpenRouter and local Ollama/LM Studio endpoints.
- MCP server so other agents can request screen observation, tasks and actions.
- Local JSONL run logs and local speech-to-text option using a loopback Whisper server.

## Core features

- Voice and screen agent that streams selected screen frames and voice to a configured model provider.
- Live mode can act while a user is speaking; planner/decision-model split for longer actions and bounded checks.
- Dry-run, Background, Drive and Guide modes; Guide mode explains and points without taking actions.
- User input pauses the agent; Esc twice invokes the kill switch; irreversible operations request confirmation.
- MCP and WebSocket interfaces reuse the action safety gate.

## Source-level review observations

- The executor converts validated command objects into OS input events and includes a type-length backstop; the live agent routes tool calls through command parsing, resolution and the safety gate.
- README says the CLI defaults to dry-run and requires explicit live mode before injecting input.
- SECURITY.md says the application streams the screen to the selected model provider after a clear consent step. Private mode limits capture to one selected app.
- Password text values are not read or sent. macOS screenshot masking for Chromium/browser password fields is described as best-effort and not yet verified on a real Mac; custom controls, accessibility-unavailable elements and Python-only capture are not covered.
- The project says it has no remote telemetry; local run JSONL files can still contain prompts, typed text and model output and should be treated as sensitive.

## Limitations and security considerations

- This application has powerful screen and input permissions. Use a local model when screen data must not leave the device, and exclude sensitive applications where appropriate.
- Do not assume password-field masking is complete across browsers, custom controls or non-macOS capture paths.
- Windows/Linux are preview platforms; the README says the Windows MSI is not signed yet. The macOS app itself is not Developer-ID signed and requires the user's first-run approval.
- Live model/provider traffic and provider retention policies are separate from the application's local logging statement.
- No confirmed vulnerability was established by the selected static review.

## Evidence and review boundary

- [README](https://github.com/walidboulanouar/freefall/blob/main/README.md)
- [MIT LICENSE](https://github.com/walidboulanouar/freefall/blob/main/LICENSE)
- [SECURITY.md](https://github.com/walidboulanouar/freefall/blob/main/SECURITY.md)
- [pyproject.toml](https://github.com/walidboulanouar/freefall/blob/main/pyproject.toml)
- [Live agent](https://github.com/walidboulanouar/freefall/blob/main/src/freefall/live/agent.py)
- [Action executor](https://github.com/walidboulanouar/freefall/blob/main/src/freefall/act/executor.py)

No install, screen recording, microphone capture, model call, input injection, password-field test, desktop permission test, benchmark or penetration test was performed.
