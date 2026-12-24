# awslabs/aws-fluent-plugin-kinesis

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-fluent-plugin-kinesis
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:15:06+00:00

## Project purpose

A fluentd output plugin to send events to [Amazon Kinesis Data Streams][streams] and [Amazon Data Firehose][firehose]. The plugin also supports [KPL Aggregated Record Format][kpl].

## Why this project is used

Amazon Kinesis output plugin for Fluentd

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/fluent/plugin/gen/kinesis_aggregation_pb.rb, lib/fluent/plugin/kinesis.rb, lib/fluent/plugin/kinesis_helper/aggregator.rb, lib/fluent/plugin/kinesis_helper/api.rb

## Setup and usage

- Installation: $ gem install fluent-plugin-kinesis --no-document
- Installation: If you would like to build by yourself and install, you can build and install as follows:
- Installation: $ git clone https://github.com/awslabs/aws-fluent-plugin-kinesis.git
- Installation: $ cd aws-fluent-plugin-kinesis
- Installation: $ bundle exec rake build
- Installation: $ bundle exec rake install
- Installation: If using td-agent v4 or lower (EOL), use td-agent-gem:
- Installation: $ td-agent-gem install fluent-plugin-kinesis

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-fluent-plugin-kinesis/blob/main/README.md
- README SHA: 87bab90b4af12a4fd17145785b15c4e7be3b5016
- Manifests: Gemfile, Makefile
- Sampled source files: lib/fluent/plugin/gen/kinesis_aggregation_pb.rb, lib/fluent/plugin/kinesis.rb, lib/fluent/plugin/kinesis_helper/aggregator.rb, lib/fluent/plugin/kinesis_helper/api.rb
- Git tree state: captured
- Evidence fingerprint: 2d874fd957e4e266d55ceab0538009ac1b338397a85efc3201770c3ea85e969b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
