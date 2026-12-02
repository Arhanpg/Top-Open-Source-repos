---
repository: zhouxiaoka/autoclip
url: https://github.com/zhouxiaoka/autoclip
category: computer-vision-multimedia
subcategory: video-editing
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E2 / Actively developed.
---

# zhouxiaoka/autoclip

**GitHub:** [https://github.com/zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)  
**Category:** computer-vision-multimedia / video-editing  
**Source-report category:** 11. Computer Vision and Multimedia  
**Stars in report (2026-12-02):** 20,700  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Local-first desktop, CLI, Docker, and MCP studio replacing paid OpusClip subscriptions—automatically turning long podcasts, streams, and interviews into vertical captioned shorts with covers and platform copy for YouTube Shorts, Reels, TikTok, Douyin, and Xiaohongshu.

## Why it is useful

Demonstrates how an independent maintainer can ship a local-first multimedia studio featuring hardware-accelerated FFmpeg rendering, author-reported 119 FPS CPU ONNX 3D depth effects, lossless NLE exports, and zero-key agentic MCP workflows.

## Core features

AI Style Cloner (extracts typography/palette/motion/3D depth from a reference clip in ~60s); 5 local ONNX 3D depth-behind-subject templates; 3-pane desktop timeline editor; lossless exports to Premiere Pro, DaVinci Resolve, Final Cut Pro (FCPXML), CapCut, and EDL; OBS live-replay integration; 20 UI languages (including Hindi and Arabic RTL); zero-API-key split CLI/MCP workflow for Claude Code/Cursor/Codex.

## Technology stack

Python (FastAPI, pysrt, yt-dlp, Whisper, FunASR, ONNX), React, Tauri desktop wrapper, FFmpeg, Ollama/BYOK LLM clients, Docker Compose.

## Architecture

Checkpoint-persisted multi-step pipeline verified via third-party source deep-dive: step1_outline.py splits SRT subtitles on >1s conversational pause gaps into ~30-min blocks for outline extraction, step2_timeline.py maps millisecond boundaries with strict JSON-retry validation and caches raw outputs in step2_llm_raw_output/ before FFmpeg hardware rendering.

## Installation and quick start

Download GitHub Actions SHA-256-provenance macOS ARM64 / Windows installers from Releases; or Docker git clone https://github.com/zhouxiaoka/autoclip.git && cd autoclip && cp env.example .env && docker compose up -d --build; or MCP uvx autoclip-mcp.

## Practical use cases and integration

Creator/podcast repurposing, automated technical talk clipping via Claude Code/OpenCode MCP, and private local video editing.

## Community and trend evidence

+793 stars/day on GitHub Trending (2026-12-02); featured on YouTube (@alexander-hitt, 6.2K views), brokeit.dev trending digest (Nov 23, 2026), and Quriosity-agent code deep-dive.

## License and security

MIT License; desktop builds carry GitHub Actions build- provenance.json SHA-256 verification, though macOS/Windows code-signing/notarization remains planned (issue #119, requiring xattr -dr on macOS); cloud LLM mode sends transcript text off-device.

## Limitations and risks

Solo maintainer (async support only); active bug issues on Windows Credential Manager token limit (#760), new Gemini AQ. API key format (#657), and Ollama trial failures; Intel Mac packages not yet shipped (#122).

## Engineering value score

8.71 / 10 (Usefulness: 8.8 | Popularity: P2 (C:8.8) | Trend: T1 (A:9.6) — U:8.8 P:9.2 I:8.6 Q:8.0 D:8.6 C:8.8 A:9.6 N:8.8 G:8.8 R:7.8).

## Evidence and audit status

Directly browsed GitHub repo, issues, product site, and third-party source-code deep-dive (github.com/zhouxiaoka/autoclip, Quriosity-agent). README, pipeline source logic, and issue caveats verified; raw manifests and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
