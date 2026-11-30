# aws/amazon-ec2-instance-selector

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ec2-instance-selector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:16:02+00:00

## Project purpose

There are over 800 different instance types available on EC2 which can make the process of selecting appropriate instance types difficult. Instance Selector helps you select compatible instance types for your application to run on. The command line interface can be passed resource criteria like vcpus, memory, network performance, and much more and then return the available, matching instance types.

## Why this project is used

A CLI tool and go library which recommends instance types based on resource criteria like vcpus and memory

## Core features

- Filter AWS Instance Types using declarative resource criteria like vcpus, memory, network performance, and much more!: Filter AWS Instance Types using declarative resource criteria like vcpus, memory, network performance, and much more!
  - Evidence: README.md#Major Features
- Aggregate filters allow for more opinionated instance selections like --base-instance-type and --flexible: Aggregate filters allow for more opinionated instance selections like --base-instance-type and --flexible
  - Evidence: README.md#Major Features
- Consumable as a go library or CLI: Consumable as a go library or CLI
  - Evidence: README.md#Major Features
- Interactive TUI w/ --output interactive: Interactive TUI w/ --output interactive
  - Evidence: README.md#Major Features

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/atotto/clipboard, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/pricing, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/aymanbagabas/go-osc52/v2, github.com/blang/semver/v4, github.com/charmbracelet/bubbles, github.com/charmbracelet/bubbletea, github.com/charmbracelet/colorprofile, github.com/charmbracelet/lipgloss, github.com/charmbracelet/x/ansi, github.com/charmbracelet/x/cellbuf, github.com/charmbracelet/x/term, github.com/erikgeiser/coninput, github.com/evertras/bubble-table, github.com/inconshreveable/mousetrap, github.com/lucasb-eyer/go-colorful, github.com/mattn/go-isatty, github.com/mattn/go-localereader, github.com/mattn/go-runewidth, github.com/mitchellh/go-homedir, github.com/muesli/ansi, github.com/muesli/cancelreader, github.com/muesli/reflow, github.com/muesli/termenv, github.com/oliveagle/jsonpath, github.com/patrickmn/go-cache, github.com/rivo/uniseg, github.com/sahilm/fuzzy, github.com/samber/lo, github.com/spf13/cobra, github.com/spf13/pflag, github.com/xo/terminfo, go.uber.org/multierr, golang.org/x/sys, golang.org/x/text
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, pkg/awsapi/selectorec2.go, pkg/bytequantity/bytequantity.go, pkg/bytequantity/bytequantity_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-ec2-instance-selector/blob/main/README.md
- README SHA: 442951eb61b22b89b6c9111f263ade8e9e17cf10
- Manifests: Dockerfile, go.mod, Makefile, test/license-test/Dockerfile
- Sampled source files: cmd/main.go, pkg/awsapi/selectorec2.go, pkg/bytequantity/bytequantity.go, pkg/bytequantity/bytequantity_test.go
- Git tree state: captured
- Evidence fingerprint: 8da2f4ab23e0610ab105700d45f0c04b582b82107e28b84ac7d9351d40ec10a4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
