# google/chrome-ssh-agent

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/chrome-ssh-agent
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:02:15+00:00

## Project purpose

This is a bare-bones SSH agent extension for Google Chrome™. It provides an SSH agent implementation that can be used with the Secure Shell Chrome extension.

## Why this project is used

SSH Agent for use with Google Chrome's Secure Shell extension

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Starlark, TypeScript, Shell, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/chrome, @ungap/url-search-params, github.com/bazelbuild/rules_go, github.com/chromedp/cdproto, github.com/chromedp/chromedp, github.com/chromedp/sysutil, github.com/gobwas/httphead, github.com/gobwas/pool, github.com/gobwas/ws, github.com/google/go-cmp, github.com/josharian/intern, github.com/mailru/easyjson, github.com/norunners/vert, github.com/youmark/pkcs8, golang.org/x/crypto, golang.org/x/sys, golang.org/x/tools, jsdom, mem-storage-area, typescript, web-locks
- Build/package tools: Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: go/background/main.go, go/options/main.go, html/app.ts, go/app/app.go

## Setup and usage

- Installation: Install the extension from the

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/chrome-ssh-agent/blob/master/README.md
- README SHA: 5d1237bcee2c5a3debadcb7a527f038a0f5f25d6
- Manifests: go.mod, package.json
- Sampled source files: go/background/main.go, go/options/main.go, html/app.ts, go/app/app.go
- Git tree state: captured
- Evidence fingerprint: df905ec223a5f3aff5f7089e12a334a1b3daa73a95d2ee77145c518b857dbe7d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
