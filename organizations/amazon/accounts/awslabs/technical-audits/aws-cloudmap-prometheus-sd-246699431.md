# awslabs/aws-cloudmap-prometheus-sd

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cloudmap-prometheus-sd
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:17:09+00:00

## Project purpose

A custom service discovery adapter for Prometheus that integrates with AWS Cloud Map. This leverages custom sd to output a file that can be passed as file_sd in prometheus.yaml. This will allow you to pass your targets registered under Cloud Map service to Prometheus for scraping without having to use a static config.

## Why this project is used

A custom service discovery adapter for Prometheus that integrates with AWS Cloud Map

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/alecthomas/template, github.com/alecthomas/units, github.com/aws/aws-sdk-go, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/go-kit/log, github.com/go-logfmt/logfmt, github.com/golang/protobuf, github.com/jmespath/go-jmespath, github.com/jpillora/backoff, github.com/matttproud/golang_protobuf_extensions, github.com/mwitkow/go-conntrack, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/prometheus/prometheus, github.com/stretchr/testify, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, google.golang.org/appengine, google.golang.org/protobuf, gopkg.in/alecthomas/kingpin.v2, gopkg.in/yaml.v2, gopkg.in/yaml.v3
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, pkg/adapter/adapter.go, pkg/discovery/discovery.go, pkg/discovery/discovery_test.go

## Setup and usage

- Usage: 1. Clone this repository
- Usage: git clone https://github.com/awslabs/aws-cloudmap-prometheus-sd
- Usage: >> awslabs/aws-cloudmap-prometheus-sd
- Usage: docker run -v /tmp/output:/output awslabs/aws-cloudmap-prometheus-sd --help
- Usage: usage: aws-cloudmap-prometheus-sd usage [ ]
- Usage: Tool to generate file_sd target files for AWS Cloud Map services.
- Usage: -h, --help Show context-sensitive help (also try --help-long
- Usage: --output.file="cloudmap_sd.json"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cloudmap-prometheus-sd/blob/master/README.md
- README SHA: e148addc0b0a68d66a425e45f7b98b3f2088f0fa
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: main.go, pkg/adapter/adapter.go, pkg/discovery/discovery.go, pkg/discovery/discovery_test.go
- Git tree state: captured
- Evidence fingerprint: 55ad45868908b14429b08e176d0531a8455ca8d7e4514c66e13fb34f32dc70d5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
