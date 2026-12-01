# aws/amazon-ec2-spot-interrupter

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ec2-spot-interrupter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T08:53:42+00:00

## Project purpose

The ec2-spot-interrupter is a simple CLI tool that triggers Amazon EC2 Spot Interruption Notifications and Rebalance Recommendations.

## Why this project is used

The ec2-spot-interrupter is a simple CLI tool that triggers Amazon EC2 Spot Interruption Notifications and Rebalance Recommendations.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/atotto/clipboard, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/fis, github.com/aws/aws-sdk-go-v2/service/iam, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/aymanbagabas/go-osc52/v2, github.com/charmbracelet/bubbles, github.com/charmbracelet/bubbletea, github.com/charmbracelet/colorprofile, github.com/charmbracelet/lipgloss, github.com/charmbracelet/x/ansi, github.com/charmbracelet/x/cellbuf, github.com/charmbracelet/x/term, github.com/clipperhouse/displaywidth, github.com/clipperhouse/stringish, github.com/clipperhouse/uax29/v2, github.com/davecgh/go-spew, github.com/erikgeiser/coninput, github.com/inconshreveable/mousetrap, github.com/lucasb-eyer/go-colorful, github.com/mattn/go-isatty, github.com/mattn/go-localereader, github.com/mattn/go-runewidth, github.com/muesli/ansi, github.com/muesli/cancelreader, github.com/muesli/termenv, github.com/pmezard/go-difflib, github.com/rivo/uniseg, github.com/samber/lo, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/xo/terminfo, go.uber.org/multierr, golang.org/x/exp, golang.org/x/sys, golang.org/x/text, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, pkg/tui/main.go, pkg/cli/cli.go, pkg/itn/itn.go

## Setup and usage

- Installation: brew install ec2-spot-interrupter
- Usage: $ ec2-spot-interrupter -h
- Usage: ec2-spot-interrupter is a simple CLI tool that triggers Amazon EC2 Spot Instance Interruption Notifications and Rebalance Recommendations.
- Usage: ec2-spot-interrupter [flags]
- Usage: -c, --clean clean up the underlying simulations (default true)
- Usage: -d, --delay duration duration until the interruption notification is sent (default 15s)
- Usage: -h, --help help for ec2-spot-interrupter
- Usage: -i, --instance-ids strings instance IDs to interrupt

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-ec2-spot-interrupter/blob/main/README.md
- README SHA: f8cef0b24cce0814d3b0609e327757878527a034
- Manifests: go.mod, Makefile
- Sampled source files: cmd/main.go, pkg/tui/main.go, pkg/cli/cli.go, pkg/itn/itn.go
- Git tree state: captured
- Evidence fingerprint: 2f33c7afad5381ba4a9c084383c932a2550025b867244860d0962c15bf91b9e3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
