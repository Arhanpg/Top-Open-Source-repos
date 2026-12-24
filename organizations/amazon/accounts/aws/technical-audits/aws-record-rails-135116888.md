# aws/aws-record-rails

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-record-rails
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:56:42+00:00

## Project purpose

This gem contains Rails scaffolding generators for models and controllers using Aws::Record.

## Why this project is used

Allows the generation of aws-record models using a Rails generator

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/aws-record-rails.rb, lib/generators/aws_record/active_model.rb, lib/generators/aws_record/base.rb, lib/generators/aws_record/erb/erb_generator.rb

## Setup and usage

- Installation: Add this gem to your Rails project's Gemfile:
- Installation: gem 'aws-sdk-rails', '~> 5'
- Installation: gem 'aws-record-rails', '~> 0'
- Installation: Then run bundle install.
- Installation: This gem also brings in the following AWS gems:
- Installation: * aws-record -> aws-sdk-dynamodb
- Installation: You will have to ensure that you provide credentials for the SDK to use. See the
- Installation: latest AWS SDK for Ruby Docs

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-record-rails/blob/main/README.md
- README SHA: 5885e07e6f39993b9c41c4daa85da56aa28873c2
- Manifests: Gemfile
- Sampled source files: lib/aws-record-rails.rb, lib/generators/aws_record/active_model.rb, lib/generators/aws_record/base.rb, lib/generators/aws_record/erb/erb_generator.rb
- Git tree state: captured
- Evidence fingerprint: 8066168c55dc003d086cd3b63827418bdfe3e6ceca0b2b32b512f63e7ef16db6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
