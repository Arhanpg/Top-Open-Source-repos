---
repository: sarvamai/sarvam-ai-cookbook
url: https://github.com/sarvamai/sarvam-ai-cookbook
category: indian-multilingual-technology
subcategory: developer-cookbooks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README, LICENSE, repository layout and development requirements inspected
---

# sarvamai/sarvam-ai-cookbook

**GitHub:** [https://github.com/sarvamai/sarvam-ai-cookbook](https://github.com/sarvamai/sarvam-ai-cookbook)  
**Category:** Indian-language and multilingual technology / API cookbooks  
**Default branch:** `main`  
**Audit status:** Manual static review of README, repository layout, license and development requirements. Example notebooks/apps were not executed.

## Technology stack

- **Primary language:** Python 3.9+ for most notebooks and scripts; examples can be adapted to any language with an HTTP client or Sarvam SDK.
- **Integration model:** Sarvam AI hosted APIs, authenticated with `SARVAM_API_KEY`; this is a cookbook rather than a self-hosted model runtime.
- **API surfaces documented:** Chat completions, Saaras speech-to-text, batch STT, speech translation, Bulbul text-to-speech, instant voice cloning, text translation, transliteration, language identification and document intelligence.
- **Example project stacks:** README identifies FastAPI and Next.js projects among its examples, plus integrations with LiveKit, Pipecat, LangChain, Vercel AI SDK, n8n and other platforms.
- **Development tooling:** `requirements-dev.txt` declares Packaging, Pytest and Pytest-Cov for validator tooling.
- **License:** Apache-2.0.

## Core features

- Focused API tutorial notebooks for chat, short/long and batch speech transcription, speech translation, text-to-speech, voice cloning, translation, transliteration, language ID and document intelligence.
- End-to-end example applications, including multilingual presentation creation, localized chart generation, government-scheme summarization, voice agents, live transcription/captioning, chatbots, feedback analysis, code help and document-to-podcast workflows.
- Integration guides for external frameworks and platforms such as LiveKit and Pipecat.
- CI validation scripts and tests for cookbook content and model/API allowlist checks.
- Requires a Sarvam account/API key for live API execution; the examples do not run the underlying hosted models locally.

## Why and how it is useful

The cookbook is useful for engineers who want working starting points for integrating Indian-language speech, translation, voice, chat and document APIs into applications. Its examples reduce integration discovery time and demonstrate API orchestration patterns, but they should be treated as illustrative templates that need credential handling, error handling, privacy review and production hardening.

## Evidence and verification status

- [Upstream README](https://github.com/sarvamai/sarvam-ai-cookbook/blob/main/README.md)
- [LICENSE](https://github.com/sarvamai/sarvam-ai-cookbook/blob/main/LICENSE)
- [Development requirements](https://github.com/sarvamai/sarvam-ai-cookbook/blob/main/requirements-dev.txt)
- Verified: repo layout, tutorial topics, example-project list, integration directory, API key requirement, Python version statement and Apache-2.0 license.
- Not verified: live API behavior, pricing/rate limits, model availability, notebook execution, example-app security or production quality.
