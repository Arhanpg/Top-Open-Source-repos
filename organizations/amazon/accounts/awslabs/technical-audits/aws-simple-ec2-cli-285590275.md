# awslabs/aws-simple-ec2-cli

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-simple-ec2-cli
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:56:45+00:00

## Project purpose

AWS is no longer actively developing this project, and will archive this repository on 06/02/2025. If you have questions about this change, please raise a customer issue.

## Why this project is used

A CLI tool that simplifies the process of launching, connecting and terminating an EC2 instance.

## Core features

- Launch an instance using single command: Launch an instance using single command
  - Evidence: README.md#Major Features
- Connect to an instance using single command: Connect to an instance using single command
  - Evidence: README.md#Major Features
- Terminate an instance using single command: Terminate an instance using single command
  - Evidence: README.md#Major Features
- Interactive mode that help users to decide parameters to use: Interactive mode that help users to decide parameters to use
  - Evidence: README.md#Major Features
- Config file for more convenient launch: Config file for more convenient launch
  - Evidence: README.md#Major Features

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/atotto/clipboard, github.com/aws/amazon-ec2-instance-selector/v2, github.com/aws/aws-sdk-go, github.com/blang/semver/v4, github.com/briandowns/spinner, github.com/charmbracelet/bubbles, github.com/charmbracelet/bubbletea, github.com/charmbracelet/lipgloss, github.com/containerd/console, github.com/evertras/bubble-table, github.com/fatih/color, github.com/google/uuid, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/jmespath/go-jmespath, github.com/lucasb-eyer/go-colorful, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-localereader, github.com/mattn/go-runewidth, github.com/mitchellh/go-homedir, github.com/muesli/ansi, github.com/muesli/cancelreader, github.com/muesli/reflow, github.com/muesli/termenv, github.com/olekukonko/tablewriter, github.com/oliveagle/jsonpath, github.com/patrickmn/go-cache, github.com/rivo/uniseg, github.com/sahilm/fuzzy, github.com/spf13/cobra, github.com/spf13/pflag, go.uber.org/atomic, go.uber.org/multierr, golang.org/x/crypto, golang.org/x/exp, golang.org/x/sys, golang.org/x/term, golang.org/x/text
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, cmd/connect.go, cmd/flags.go, cmd/launch.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-simple-ec2-cli/blob/main/README.md
- README SHA: 27838e29c8f6d1f8d84d5463786494983c6f390f
- Manifests: Dockerfile, go.mod, Makefile, test/license-test/Dockerfile
- Sampled source files: main.go, cmd/connect.go, cmd/flags.go, cmd/launch.go
- Git tree state: captured
- Evidence fingerprint: 9d6986f2351d5784ea24d3f481a6cacc038094d2037aaacabd830905dd67285f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
