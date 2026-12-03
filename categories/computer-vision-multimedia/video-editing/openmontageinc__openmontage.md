---
repository: OpenMontageInc/OpenMontage
url: https://github.com/OpenMontageInc/OpenMontage
category: computer-vision-multimedia
subcategory: video-editing
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, setup.py, Python requirements, Remotion package and AGPL-3.0 LICENSE inspected
---

# OpenMontageInc/OpenMontage

**GitHub:** [https://github.com/OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)  
**Category:** Computer vision and multimedia / agentic video production and editing  
**Default branch:** `main`  
**Audit status:** Manual static review of the agent-first production architecture, pipeline manifests, Python dependencies, Remotion renderer and license. No agent workflow, provider API, rendering stage or video was executed.

## Technology stack

- **Python package:** `openmontage`, version 0.1.0 in `setup.py`; Python 3.10+.
- **Core orchestration:** YAML pipeline manifests, Markdown agent skills, JSON schemas/checkpoints and Python production tools.
- **Video composition:** Remotion 4.0.484 with React 18 and TypeScript; FFmpeg is an alternative rendering/composition path.
- **Runtime:** Node.js patched 22.23.4+, 24.22.1+ or 26.12.1+ for the Remotion composer; Python 3.10+ and FFmpeg are also required.
- **Provider integrations:** README/requirements list Google GenAI, OpenAI, Google authentication, WebSockets and optional GPU/PyTorch dependencies.
- **License:** GNU Affero General Public License v3.0 (AGPL-3.0).

## Core features

- Agent-first video-production system in which the connected AI coding assistant performs the orchestration; Python tools provide executable capabilities and persistence.
- Uses pipeline manifests for stages and success gates, Markdown director/reviewer skills for procedure and quality checks, and JSON checkpoints/decision logs for resumable jobs.
- Supports production flows including animated explainers, animation, avatar presenters, cinematic edits, clip extraction, documentary montage, localization/dubbing, podcast repurposing, screen demos and talking-head videos.
- Tool directories cover video, audio, graphics, enhancement, analysis, avatar and subtitle operations.
- README describes human approval at creative decision points, pre-compose validation, Remotion/FFmpeg rendering and post-render checks using ffprobe, frame extraction and audio analysis.
- Supports multiple external model providers and media services; the project is designed around bring-your-own-provider credentials.

## Why and how it is useful

OpenMontage is useful for creators who want an AI coding assistant to coordinate a multi-stage video workflow while keeping pipeline definitions, tool contracts and quality rules inspectable in the repository. It is broader than a conventional video editor: it handles research, scripting, asset sourcing/generation, editing, composition and post-render validation through a skills-and-tools architecture.

## Evidence and verification status

- [Upstream README](https://github.com/OpenMontageInc/OpenMontage/blob/main/README.md)
- [Python package setup](https://github.com/OpenMontageInc/OpenMontage/blob/main/setup.py)
- [Python requirements](https://github.com/OpenMontageInc/OpenMontage/blob/main/requirements.txt)
- [Remotion composer package](https://github.com/OpenMontageInc/OpenMontage/blob/main/remotion-composer/package.json)
- [LICENSE](https://github.com/OpenMontageInc/OpenMontage/blob/main/LICENSE)
- Verified: Python/Node requirements, tool/skill/pipeline architecture, renderer dependency versions and AGPL-3.0 license.
- **Provider/cost caveat:** Image/video/audio/voice generation and search use external providers whose availability, pricing and data handling are separate from OpenMontage. Bring-your-own-key does not mean those services are free or offline.
- **Local/cloud boundary:** The repository contains local tools and rendering components but depends on connected agent/model providers for the described workflows. README says local Ollama/LM Studio support is “coming soon”; do not assume fully local LLM orchestration is already available.
- **License caveat:** AGPL-3.0 has network-use source obligations for modified versions. Review the license before offering a modified hosted service.
- Not verified: tool success rates, model/provider compatibility, render quality, timeline correctness, security, GPU performance, end-to-end run cost or production readiness.
