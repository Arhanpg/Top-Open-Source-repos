# SAP/terraform-exporter-btp

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/terraform-exporter-btp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:37:53+00:00

## Project purpose

The *Terraform Exporter for SAP BTP* (btptf CLI) is a handy tool that makes it easier to bring your existing SAP Business Technology Platform (BTP) resources into Terraform. With it, you can take things like subaccounts and directories in BTP and turn them into configuration files including the import of the state. It's especially useful for teams who are moving to Terraform but still need to manage older infrastructure or SAP BTP accounts that are already set up.

## Why this project is used

The Terraform Exporter for SAP BTP is a tool that helps export resources from a SAP BTP account.  It generates Terraform scripts for the import of resources and enables the import of the Terraform state.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, Shell, Ruby, Tcl, Makefile, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/AlecAivazis/survey/v2, github.com/agext/levenshtein, github.com/apparentlymart/go-textseg/v15, github.com/apparentlymart/go-textseg/v17, github.com/clipperhouse/uax29/v2, github.com/cloudfoundry/go-cfclient/v3, github.com/codegangsta/inject, github.com/danieljoos/wincred, github.com/davecgh/go-spew, github.com/fatih/color, github.com/fsnotify/fsnotify, github.com/go-martini/martini, github.com/go-viper/mapstructure/v2, github.com/godbus/dbus/v5, github.com/google/go-cmp, github.com/google/uuid, github.com/hashicorp/go-uuid, github.com/hashicorp/hcl/v2, github.com/inconshreveable/mousetrap, github.com/jedib0t/go-pretty/v6, github.com/kballard/go-shellquote, github.com/martini-contrib/render, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/mgutz/ansi, github.com/mitchellh/go-wordwrap, github.com/oxtoacart/bpool, github.com/pelletier/go-toml/v2, github.com/rivo/uniseg, github.com/rogpeppe/go-internal, github.com/sagikazarmark/locafero, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/spf13/viper, github.com/stretchr/testify, github.com/subosito/gotenv, github.com/theckman/yacspin, github.com/zalando/go-keyring, github.com/zclconf/go-cty, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/tools
- Build/package tools: Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, cmd/cmdDocsHelper.go, cmd/cmdMarkdownHelper.go, cmd/createJson.go

## Setup and usage

No setup information established.

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/terraform-exporter-btp/blob/main/README.md
- README SHA: 1bb0cc7e344f249cb7b856e370e6f10ee7f6bb3f
- Manifests: go.mod, Makefile, .github/scripts/package.json
- Sampled source files: main.go, cmd/cmdDocsHelper.go, cmd/cmdMarkdownHelper.go, cmd/createJson.go
- Git tree state: captured
- Evidence fingerprint: fe53de72862cf1a47cf9e17015c01b5bf1b5c38cb092a9722efcb5180e51d0ca

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
