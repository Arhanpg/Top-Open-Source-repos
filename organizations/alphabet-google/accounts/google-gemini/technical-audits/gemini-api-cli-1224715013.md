# google-gemini/gemini-api-cli

- Company: Alphabet (Google)
- Account: google-gemini
- Repository: https://github.com/google-gemini/gemini-api-cli
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T13:15:56+00:00

## Project purpose

**Gemini models and managed agents for the agent you already use.**

## Why this project is used

An (experimental) CLI for the Gemini API

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, TypeScript, Shell, PowerShell, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, al.essio.dev/pkg/shellescape, charm.land/bubbles/v2, charm.land/bubbletea/v2, charm.land/lipgloss/v2, github.com/alpkeskin/gotoon, github.com/atotto/clipboard, github.com/charmbracelet/colorprofile, github.com/charmbracelet/ultraviolet, github.com/charmbracelet/x/ansi, github.com/charmbracelet/x/term, github.com/charmbracelet/x/termios, github.com/charmbracelet/x/windows, github.com/clipperhouse/displaywidth, github.com/clipperhouse/uax29/v2, github.com/cpuguy83/go-md2man/v2, github.com/danieljoos/wincred, github.com/godbus/dbus/v5, github.com/google/go-cmp, github.com/gorilla/websocket, github.com/inconshreveable/mousetrap, github.com/itchyny/gojq, github.com/itchyny/timefmt-go, github.com/lucasb-eyer/go-colorful, github.com/mattn/go-runewidth, github.com/muesli/cancelreader, github.com/rivo/uniseg, github.com/russross/blackfriday/v2, github.com/spf13/cobra, github.com/spf13/pflag, github.com/spyzhov/ajson, github.com/xo/terminfo, github.com/zalando/go-keyring, go.ate.dev/substrate, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3, tsx, typescript, wrangler
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/gemini-api/main.go, cmd/gendocs/main.go, cmd/gendocs/main_test.go, evals/harness-comparison/src/harnesses.ts

## Setup and usage

- Installation: curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash
- Installation: **Windows (PowerShell)**
- Installation: iwr -useb https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.ps1 | iex
- Installation: go install github.com/google-gemini/gemini-api-cli/cmd/gemini-api@latest
- Installation: For version pinning and Go version requirements, see the installation guide. For manual downloads, get prebuilt binaries from GitHub Releases.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google-gemini/gemini-api-cli/blob/main/README.md
- README SHA: 0e241a17a39e58be9d4e3331078f8750a8d13207
- Manifests: go.mod, evals/harness-comparison/package.json, docs/self-hosted/agent-substrate/go.mod, docs/self-hosted/containers/Dockerfile, docs/self-hosted/providers/cloudflare/Dockerfile, docs/self-hosted/providers/cloudflare/package.json
- Sampled source files: cmd/gemini-api/main.go, cmd/gendocs/main.go, cmd/gendocs/main_test.go, evals/harness-comparison/src/harnesses.ts
- Git tree state: captured
- Evidence fingerprint: b15e417f0fc335310b10b6a52f83558c86f8bcc9e675b6511d07615300d889ae

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
