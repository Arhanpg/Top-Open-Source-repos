# aws/aws-activejob-sqs-ruby

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-activejob-sqs-ruby
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T01:00:59+00:00

## Project purpose

This gem contains ActiveJob adapters for Amazon Simple Queue Service (SQS).

## Why this project is used

This gem contains ActiveJob adapters for Amazon Simple Queue Service (SQS).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/active_job/queue_adapters/sqs_adapter.rb, lib/active_job/queue_adapters/sqs_adapter/params.rb, lib/active_job/queue_adapters/sqs_async_adapter.rb, lib/aws-activejob-sqs.rb

## Setup and usage

- Installation: Add this gem to your Rails project's Gemfile:
- Installation: gem 'aws-activejob-sqs', '~> 1'
- Installation: gem 'aws-sdk-rails', '~> 5'
- Installation: Then run bundle install.
- Installation: This gem also brings in the following AWS gems:
- Installation: You will have to ensure that you provide credentials for the SDK to use. See the
- Installation: latest AWS SDK for Ruby Docs
- Installation: If you're running your Rails application on Amazon EC2, the AWS SDK will

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-activejob-sqs-ruby/blob/main/README.md
- README SHA: c4f7291708a4cf6376afec74a11c98caecaabfc0
- Manifests: Gemfile
- Sampled source files: lib/active_job/queue_adapters/sqs_adapter.rb, lib/active_job/queue_adapters/sqs_adapter/params.rb, lib/active_job/queue_adapters/sqs_async_adapter.rb, lib/aws-activejob-sqs.rb
- Git tree state: captured
- Evidence fingerprint: 7672c5f173286e473a78d8ccf710d52a8343000a7bf4b4b6a646d7d2ebf111fa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
