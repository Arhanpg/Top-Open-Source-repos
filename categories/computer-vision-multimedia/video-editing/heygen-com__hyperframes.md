---
repository: heygen-com/hyperframes
url: https://github.com/heygen-com/hyperframes
category: computer-vision-multimedia
subcategory: video-editing
discovery_date: 2026-12-18
audit_status: batch2_verified
audit_date: 2026-12-18
verification_scope: Current README, Apache-2.0 LICENSE, monorepo/package manifests, security policy, Chrome sandbox selection and safe-path implementation inspected
---

# heygen-com/hyperframes

**GitHub:** [https://github.com/heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)  
**Category:** Computer vision and multimedia / video authoring and rendering  
**Default branch:** `main`  
**Repository metadata at review:** 109,865 stars; 10,239 forks; latest push 2026-12-18; Apache-2.0 licence.  
**Audit status:** New discovery; manual static review of the HTML-to-video architecture, package boundaries and selected browser-rendering safeguards. No project was rendered and no media was processed.

## Technology stack

- **Core framework:** HTML, CSS, JavaScript and seekable animation rendered into MP4 video.
- **Engine:** TypeScript/JavaScript packages using Puppeteer/Chrome and FFmpeg.
- **Producer:** Chrome BeginFrame-oriented producer; package manifest documents standard, server, distributed and S3 entry points.
- **Monorepo:** Bun workspaces under packages/*, with scripts for build, tests, rendering parity, performance gates and release validation.
- **Runtime:** Node.js 22.19+ is advertised in the root README; Bun is used as the workspace package manager/runtime in repository scripts.
- **License:** Apache-2.0 at repository root. Third-party media, fonts and embedded assets may carry separate rights.

## Core features

- Use HTML and web technologies as editable video scenes.
- Render deterministic/seeking video output for frame-accurate edits.
- Provide CLI and agent skill integrations, plus browser/desktop studio experiences.
- Compose server, distributed and S3-backed rendering paths through separate packages.
- Expose reusable packages for parsing, rendering, timeline/media handling and studio workflows.

## Source-level review observations

- The core package exports safety-related modules for HTML attributes, safe paths, Chrome sandbox handling, load limits, telemetry redaction and preview/network policies.
- The inspected safe-path code resolves paths and checks project-root containment, including special handling for symlinks and missing path segments.
- The inspected Chrome sandbox selector keeps Chrome sandboxing enabled where the Linux host can provide it. It detects root/container/serverless or blocked-user-namespace situations; in those environments it can select Chrome's no-sandbox flags.
- This fallback is a compatibility behavior, not evidence of a vulnerability by itself. However, rendering untrusted projects/media inside a root/container environment can mean Chromium is launched without its normal sandbox; isolate render workers, restrict filesystem mounts and network egress, and avoid passing secrets to the renderer.
- The repository SECURITY.md asks for private GitHub Security Advisory reports and lists supported 0.x releases.

## Why and how it is useful

HyperFrames is a strong fit for agent-driven video generation and editing workflows because it uses a real web project as the editable source of a video. Developers can generate and revise scenes with HTML/CSS/JavaScript and render through a reusable package stack rather than being confined to a proprietary timeline editor.

## Limitations and caveats

- Render fidelity and performance depend on Chrome version, FFmpeg build, codecs, fonts, GPU acceleration and target media.
- Browser rendering is a meaningful trust boundary when users supply HTML, media or external assets; enforce worker isolation and resource limits.
- The root README describes deterministic output; this was not independently reproduced across machines or render backends.
- The test scripts include Docker execution with seccomp disabled for a local test path; that should not be generalized to production deployment settings.
- Apache-2.0 covers the project's code; embedded fonts, sample media and downloaded assets require separate licence review.
- No confirmed vulnerability was established by the selected static review.

## Evidence and review boundary

- [README](https://github.com/heygen-com/hyperframes/blob/main/README.md)
- [Apache-2.0 LICENSE](https://github.com/heygen-com/hyperframes/blob/main/LICENSE)
- [Root package manifest](https://github.com/heygen-com/hyperframes/blob/main/package.json)
- [Engine package manifest](https://github.com/heygen-com/hyperframes/blob/main/packages/engine/package.json)
- [Producer package manifest](https://github.com/heygen-com/hyperframes/blob/main/packages/producer/package.json)
- [Security policy](https://github.com/heygen-com/hyperframes/blob/main/SECURITY.md)
- [Chrome sandbox selection](https://github.com/heygen-com/hyperframes/blob/main/packages/core/src/chromeSandbox.ts)
- [Safe-path implementation](https://github.com/heygen-com/hyperframes/blob/main/packages/core/src/safePath.ts)

No install, build, browser launch, video render, media decode, network test, benchmark or penetration test was performed.
