# aws/copilot-cli

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/copilot-cli
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:56:12+00:00

## Project purpose

AWS Copilot CLI will reach end-of-support on June 12, 2026. After this date, the tool will no longer receive updates, security patches, or technical support. We recommend migrating to alternative solutions as soon as possible to ensure continued support and access to the latest features. For more information, refer to our blogpost.

## Why this project is used

AWS Copilot CLI will reach end-of-support on June 12, 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, JavaScript, HTML, Makefile, Dockerfile, TypeScript, Python, Shell, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-acm, @aws-sdk/client-apprunner, @aws-sdk/client-cloudformation, @aws-sdk/client-ecs, @aws-sdk/client-elastic-load-balancing-v2, @aws-sdk/client-resource-groups-tagging-api, @aws-sdk/client-route-53, @aws-sdk/client-s3, @aws-sdk/client-sfn, @aws-sdk/client-sqs, @aws-sdk/core, @aws-sdk/credential-providers, ansi-regex, aws-sdk-client-mock, axios, babel-minify, eslint, eslint-config-standard, eslint-plugin-import, eslint-plugin-node, eslint-plugin-promise, eslint-plugin-standard, github.com/AlecAivazis/survey/v2, github.com/Netflix/go-expect, github.com/agext/levenshtein, github.com/aws/aws-sdk-go, github.com/briandowns/spinner, github.com/containerd/typeurl/v2, github.com/davecgh/go-spew, github.com/docker/docker, github.com/docker/go-connections, github.com/docker/go-units, github.com/dustin/go-humanize, github.com/fatih/color, github.com/fatih/structs, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-task/slim-sprig/v3, github.com/gogo/protobuf, github.com/golang/mock, github.com/google/go-cmp, github.com/google/pprof, github.com/google/shlex, github.com/google/uuid, github.com/hinshun/vt10x, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/jmespath/go-jmespath, github.com/kballard/go-shellquote, github.com/lnquy/cron, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mgutz/ansi, github.com/moby/buildkit, github.com/moby/patternmatcher, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/robfig/cron/v3, github.com/spf13/afero, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/xlab/treeprint, glob-parent, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/tools, google.golang.org/protobuf, gopkg.in/ini.v1, gopkg.in/yaml.v3, gotest.tools/v3, jest, json-schema, lambda-tester, minimatch, minimist, mkdocs-macros-plugin, mkdocs-redirects, mkdocs-static-i18n, nock, set-value, sinon, tmpl, ts-jest, ws, yargs-parser
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/copilot/main.go, e2e/app-with-domain/src/index.js, e2e/apprunner/back-end/main.go, e2e/apprunner/front-end/main.go

## Setup and usage

- Installation: To install with homebrew:
- Installation: $ brew install aws/tap/copilot-cli
- Installation: To install manually, we're distributing binaries from our GitHub releases:
- Installation: Instructions for installing Copilot for your platform
- Installation: | Platform | Command to install |
- Installation: | macOS | curl -Lo copilot https://github.com/aws/copilot-cli/releases/latest/download/copilot-darwin && chmod +x copilot && sudo mv copilot /usr/local/bin/copilot && copilot --help |
- Installation: | Linux x86 (64-bit) | curl -Lo copilot https://github.com/aws/copilot-cli/releases/latest/download/copilot-linux && chmod +x copilot && sudo mv copilot /usr/local/bin/copilot && copilot --help |
- Installation: | Linux (ARM) | curl -Lo copilot https://github.com/aws/copilot-cli/releases/latest/download/copilot-linux-arm64 && chmod +x copilot && sudo mv copilot /usr/local/bin/copilot && copilot --help |

## Limitations and caveats

- Security disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions here or email AWS security directly at aws-security@amazon.com.

## Evidence and provenance

- README: https://github.com/aws/copilot-cli/blob/mainline/README.md
- README SHA: e1cf04ebbc75bf81e40b9e7572cd34047933c8d2
- Manifests: Dockerfile, go.mod, Makefile, requirements.txt, cf-custom-resources/package.json, e2e/Dockerfile
- Sampled source files: cmd/copilot/main.go, e2e/app-with-domain/src/index.js, e2e/apprunner/back-end/main.go, e2e/apprunner/front-end/main.go
- Git tree state: captured
- Evidence fingerprint: 0f17155b78448a2f6073dbd3defe2fb308d76ff3df6c033eef9306997db1ae35

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
