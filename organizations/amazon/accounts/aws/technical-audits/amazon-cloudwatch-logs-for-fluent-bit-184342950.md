# aws/amazon-cloudwatch-logs-for-fluent-bit

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-cloudwatch-logs-for-fluent-bit
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:00:01+00:00

## Project purpose

**NOTE: A new higher performance Fluent Bit CloudWatch Logs Plugin has been released.** Check out our official guidance.

## Why this project is used

A Fluent Bit output plugin for CloudWatch Logs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/amazon-kinesis-firehose-for-fluent-bit, github.com/aws/aws-sdk-go, github.com/davecgh/go-spew, github.com/fluent/fluent-bit-go, github.com/golang/mock, github.com/jmespath/go-jmespath, github.com/json-iterator/go, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/pmezard/go-difflib, github.com/segmentio/ksuid, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/ugorji/go/codec, github.com/valyala/bytebufferpool, github.com/valyala/fasttemplate, golang.org/x/sys, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cloudwatch/cloudwatch.go, cloudwatch/cloudwatch_test.go, cloudwatch/generate_mock.go, cloudwatch/handlers.go

## Setup and usage

- Usage: Run make to build ./bin/cloudwatch.so. Then use with Fluent Bit:
- Usage: ./fluent-bit -e ./cloudwatch.so -i cpu \
- Usage: -p "region=us-west-2" \
- Usage: -p "log_group_name=fluent-bit-cloudwatch" \
- Usage: -p "log_stream_name=testing" \
- Usage: -p "auto_create_group=true"
- Usage: For building Windows binaries, we need to install mingw-w64 for cross-compilation. The same can be done using-
- Usage: sudo apt-get install -y gcc-multilib gcc-mingw-w64

## Limitations and caveats

- Security disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions here or email AWS security directly at aws-security@amazon.com.

## Evidence and provenance

- README: https://github.com/aws/amazon-cloudwatch-logs-for-fluent-bit/blob/mainline/README.md
- README SHA: d0ce29e454fd13eb7bba6d0453bfa3e2a2e84693
- Manifests: go.mod, Makefile
- Sampled source files: cloudwatch/cloudwatch.go, cloudwatch/cloudwatch_test.go, cloudwatch/generate_mock.go, cloudwatch/handlers.go
- Git tree state: captured
- Evidence fingerprint: 4c1bf341c13f9f7f974a50ecbc50126ec9669d5fda94d71b997cd1e1a335899a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
