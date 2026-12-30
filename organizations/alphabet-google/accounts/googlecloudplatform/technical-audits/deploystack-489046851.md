# GoogleCloudPlatform/deploystack

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/deploystack
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:01:28+00:00

## Project purpose

DeployStack is a one click solution for running Terraform projects for Google Cloud Platfom using Cloud Shell. It uses Open in Cloud Shell to guide users from a link to a series or questions to help them install a Terraform solution in their own Google Cloud Platform project space - prompting them to choose answers to questions like "What [datacenter] zone do you want to install in?" And presenting the options to guide them to pic the settings that are right for them.

## Why this project is used

An extension to Google Cloud's Open In Cloud Shell that turns a terraform project into a one click deployable on Google Cloud

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/compute, cloud.google.com/go/compute/metadata, cloud.google.com/go/domains, cloud.google.com/go/iam, cloud.google.com/go/longrunning, cloud.google.com/go/scheduler, cloud.google.com/go/storage, github.com/Microsoft/go-winio, github.com/agext/levenshtein, github.com/apparentlymart/go-textseg/v13, github.com/atotto/clipboard, github.com/aymanbagabas/go-osc52/v2, github.com/charmbracelet/bubbles, github.com/charmbracelet/bubbletea, github.com/charmbracelet/lipgloss, github.com/containerd/console, github.com/davecgh/go-spew, github.com/emirpasic/gods, github.com/go-test/deep, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/go-github, github.com/google/go-querystring, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/hashicorp/hcl, github.com/hashicorp/hcl/v2, github.com/hashicorp/terraform-config-inspect, github.com/jbenet/go-context, github.com/kevinburke/ssh_config, github.com/kr/pretty, github.com/kr/text, github.com/kylelemons/godebug, github.com/lucasb-eyer/go-colorful, github.com/mattn/go-isatty, github.com/mattn/go-localereader, github.com/mattn/go-runewidth, github.com/mitchellh/go-homedir, github.com/mitchellh/go-wordwrap, github.com/muesli/ansi, github.com/muesli/cancelreader, github.com/muesli/reflow, github.com/muesli/termenv, github.com/nyaruka/phonenumbers, github.com/otiai10/copy, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/rivo/uniseg, github.com/sahilm/fuzzy, github.com/sergi/go-diff, github.com/src-d/gcfg, github.com/stretchr/testify, github.com/xanzy/ssh-agent, github.com/zclconf/go-cty, go.opencensus.io, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/tools, golang.org/x/xerrors, google.golang.org/api, google.golang.org/appengine, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/check.v1, gopkg.in/src-d/go-billy.v4, gopkg.in/src-d/go-git.v4, gopkg.in/warnings.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/basic-docker/main.go, cmd/basic/main.go, cmd/multi/main.go, cmd/new-ui/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/deploystack/blob/main/README.md
- README SHA: 25ea07934c574ef6253c6263d4bdafdb35edf2f8
- Manifests: Dockerfile, go.mod, docker/Dockerfile
- Sampled source files: cmd/basic-docker/main.go, cmd/basic/main.go, cmd/multi/main.go, cmd/new-ui/main.go
- Git tree state: captured
- Evidence fingerprint: 3384af068d5d0f086dd42093c2081c8ccfed70b7fa2be2828c93a2b1d2f8ec11

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
