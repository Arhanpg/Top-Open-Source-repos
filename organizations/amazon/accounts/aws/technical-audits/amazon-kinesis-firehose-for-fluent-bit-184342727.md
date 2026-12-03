# aws/amazon-kinesis-firehose-for-fluent-bit

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-kinesis-firehose-for-fluent-bit
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:38:32+00:00

## Project purpose

**NOTE: A new higher performance Fluent Bit Firehose Plugin has been released.** Check out our official guidance.

## Why this project is used

A Fluent Bit output plugin for Amazon Kinesis Data Firehose

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go, github.com/davecgh/go-spew, github.com/fluent/fluent-bit-go, github.com/golang/mock, github.com/jmespath/go-jmespath, github.com/json-iterator/go, github.com/lestrrat-go/strftime, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/pmezard/go-difflib, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/ugorji/go/codec, golang.org/x/sys, gopkg.in/yaml.v3
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: firehose/firehose.go, firehose/firehose_test.go, firehose/generate_mock.go, firehose/mock_firehose/mock.go

## Setup and usage

- Usage: Run make to build ./bin/firehose.so. Then use with Fluent Bit:
- Usage: ./fluent-bit -e ./firehose.so -i cpu \
- Usage: -p "region=us-west-2" \
- Usage: -p "delivery_stream=example-stream"
- Usage: For building Windows binaries, we need to install mingw-64w for cross-compilation. The same can be done using-
- Usage: sudo apt-get install -y gcc-multilib gcc-mingw-w64
- Usage: After this step, run make windows-release to build ./bin/firehose.dll. Then use with Fluent Bit on Windows:
- Usage: ./fluent-bit.exe -e ./firehose.dll -i dummy

## Limitations and caveats

- Security disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions here or email AWS security directly at aws-security@amazon.com.

## Evidence and provenance

- README: https://github.com/aws/amazon-kinesis-firehose-for-fluent-bit/blob/mainline/README.md
- README SHA: b27f64c2a7abc3bbec80cbd9003f8fa36e468e25
- Manifests: go.mod, Makefile
- Sampled source files: firehose/firehose.go, firehose/firehose_test.go, firehose/generate_mock.go, firehose/mock_firehose/mock.go
- Git tree state: captured
- Evidence fingerprint: 01b15e9b9ad9ae8b15380fc4586eb85a3dbf66ea8fb910bf88637e200b1564dd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
