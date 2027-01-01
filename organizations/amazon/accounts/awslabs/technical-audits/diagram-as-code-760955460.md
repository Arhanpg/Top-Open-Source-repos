# awslabs/diagram-as-code

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/diagram-as-code
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:09:19+00:00

## Project purpose

This command line interface (CLI) tool enables drawing infrastructure diagrams for Amazon Web Services through YAML code. It facilitates diagram-as-code without relying on image libraries.

## Why this project is used

Diagram-as-code for AWS architecture.

## Core features

- **Compliant with AWS architecture guidelines**: **Compliant with AWS architecture guidelines**
  - Evidence: README.md#Features
- **Lightweight & CI/CD-friendly**: **Lightweight & CI/CD-friendly**
  - Evidence: README.md#Features
- **Integrate with your Infrastructure as Code**: **Integrate with your Infrastructure as Code**
  - Evidence: README.md#Features
- **As a drawing library**: **As a drawing library**
  - Evidence: README.md#Features
- **Extensible**: **Extensible**
  - Evidence: README.md#Features
- **Resource Types** - Available AWS resources and diagram elements: **Resource Types** - Available AWS resources and diagram elements
  - Evidence: README.md#Core Features
- **Links** - Connecting resources with arrows and lines: **Links** - Connecting resources with arrows and lines
  - Evidence: README.md#Core Features
- **Templates** - Using Go templates for dynamic diagrams: **Templates** - Using Go templates for dynamic diagrams
  - Evidence: README.md#Advanced Features
- **UnorderedChildren** - Automatic child reordering for optimal layouts: **UnorderedChildren** - Automatic child reordering for optimal layouts
  - Evidence: README.md#Advanced Features
- **Auto-positioning** - Smart link positioning: **Auto-positioning** - Smart link positioning
  - Evidence: README.md#Advanced Features
- **Link Grouping Offset** - Prevent link overlap: **Link Grouping Offset** - Prevent link overlap
  - Evidence: README.md#Advanced Features
- **BorderChildren** - Place resources on borders: **BorderChildren** - Place resources on borders
  - Evidence: README.md#Advanced Features

## Technology stack

- Languages: Go, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws-cloudformation/rain, github.com/chzyer/readline, github.com/golang/freetype, github.com/google/uuid, github.com/gookit/color, github.com/inconshreveable/mousetrap, github.com/mark3labs/mcp-go, github.com/nathan-fiscaletti/consolesize-go, github.com/sirupsen/logrus, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/xo/terminfo, github.com/yosida95/uritemplate/v3, golang.org/x/exp, golang.org/x/image, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/awsdac-mcp-server/main.go, cmd/awsdac/main.go, tools/mapcheck/main.go, cmd/awsdac-mcp-server/main_test.go

## Setup and usage

- Usage: -c, --cfn-template [beta] Create diagram from CloudFormation template
- Usage: -d, --dac-file [beta] Generate YAML file in dac (diagram-as-code) format from CloudFormation template
- Usage: --embed-yaml Embed the input YAML (including comments) in the output PNG metadata
- Usage: -h, --help help for awsdac
- Usage: -o, --output string Output file name (default "output.png")
- Usage: --override-def-file string For testing purpose, override DefinitionFiles to another url/local file
- Usage: -t, --template Processes the input file as a template according to text/template.
- Usage: -v, --verbose Enable verbose logging

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/diagram-as-code/blob/main/README.md
- README SHA: 121feec402f8963e26e719c24bdd0a3e66fa342d
- Manifests: go.mod, tools/mapcheck/go.mod
- Sampled source files: cmd/awsdac-mcp-server/main.go, cmd/awsdac/main.go, tools/mapcheck/main.go, cmd/awsdac-mcp-server/main_test.go
- Git tree state: captured
- Evidence fingerprint: 056f0e273447bdb4359f8970b452bcc45ef7616eee24ee67104bf7d343aba1ea

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
