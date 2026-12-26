# aws/ec2-macos-utils

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/ec2-macos-utils
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:04:55+00:00

## Project purpose

**EC2 macOS Utils** is a CLI-based utility that provides commands for customizing AWS EC2 Mac instances. Currently, there exists one command (grow) for resizing volumes to their maximum size. This is done by wrapping diskutil(8), gathering disk information, and resizing the disk.

## Why this project is used

Amazon EC2 macOS Utils provides common commands for Mac instances.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/BurntSushi/toml, github.com/Masterminds/semver, github.com/cpuguy83/go-md2man/v2, github.com/docker/go-units, github.com/dustin/go-humanize, github.com/inconshreveable/mousetrap, github.com/russross/blackfriday/v2, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, go.uber.org/mock, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/sync, golang.org/x/sys, golang.org/x/telemetry, golang.org/x/tools, howett.net/plist
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/ec2-macos-utils/main.go, internal/cmd/gen-docs/main.go, internal/cmd/check_imds.go, internal/cmd/debug.go

## Setup and usage

- Usage: The utility will be installed by default for all AMIs vended by AWS after December 8, 2021.
- Usage: ec2-macos-utils is also available as a cask for install and updates via AWS' Homebrew tap.
- Usage: See the ec2-macos-utils docs for more information.

## Limitations and caveats

- Security: See the Security section of CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/ec2-macos-utils/blob/main/README.md
- README SHA: 1ad38553112eb6b8d5e9ba6433c22f0ec5ab2a15
- Manifests: go.mod, Makefile, ci/Makefile
- Sampled source files: cmd/ec2-macos-utils/main.go, internal/cmd/gen-docs/main.go, internal/cmd/check_imds.go, internal/cmd/debug.go
- Git tree state: captured
- Evidence fingerprint: 2208dde4fe1478027169e26bcddce5a669cf9b8194218c379048c9cdba000760

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
