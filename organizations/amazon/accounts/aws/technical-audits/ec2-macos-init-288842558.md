# aws/ec2-macos-init

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/ec2-macos-init
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:02:31+00:00

## Project purpose

**EC2 macOS Init** is the launch daemon used to initialize Mac instances within EC2. It runs many tasks quickly and in parallel through the use of Priority Groups. Priority Groups are logical groupings of tasks which can be run at the same time without impacting each other. EC2 macOS Init will wait for all modules in a priority group to complete before moving on to the next group.

## Why this project is used

EC2 macOS Init is the launch daemon used to initialize Mac instances within EC2.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/BurntSushi/toml, github.com/digineo/go-logwrap, github.com/digineo/go-ping, github.com/google/go-cmp, github.com/stretchr/testify, go.yaml.in/yaml/v3, golang.org/x/net, golang.org/x/sys
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, lib/ec2macosinit/command.go, lib/ec2macosinit/config.go, lib/ec2macosinit/fatalcount.go

## Setup and usage

- Usage: Most of the time, no interaction with EC2 macOS Init will be needed. It is automatically run on every boot by launchd
- Usage: using the included com.amazon.ec2.macos-init.plist file. However, it can also be used interactively with the

## Limitations and caveats

- Security: See the Security section of CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/ec2-macos-init/blob/master/README.md
- README SHA: 5474a5b983c6fa2225ef587011c720750be25494
- Manifests: go.mod, Makefile, ci/Makefile
- Sampled source files: main.go, lib/ec2macosinit/command.go, lib/ec2macosinit/config.go, lib/ec2macosinit/fatalcount.go
- Git tree state: captured
- Evidence fingerprint: d5aa3c8ea0f94b7889a59c329a0b4d6d673269bc8a26a85dca1d58e03a3100be

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
