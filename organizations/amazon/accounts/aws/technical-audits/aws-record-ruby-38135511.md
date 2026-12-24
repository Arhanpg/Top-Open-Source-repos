# aws/aws-record-ruby

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-record-ruby
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:58:26+00:00

## Project purpose

A data mapping abstraction over the AWS SDK for Ruby's client for Amazon DynamoDB.

## Why this project is used

Official repository for the aws-record gem, an abstraction for Amazon DynamoDB.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby, Gherkin, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/aws-record.rb, lib/aws-record/record.rb, lib/aws-record/record/attribute.rb, lib/aws-record/record/attributes.rb

## Setup and usage

- Installation: Aws::Record is available as the aws-record gem from RubyGems.
- Installation: gem install 'aws-record'
- Installation: gem 'aws-record', '~> 2.0'
- Installation: This automatically includes a dependency on the aws-sdk-dynamodb gem (part of the modular version-3 of
- Installation: the AWS SDK for Ruby. If you need to pin to a specific version,
- Installation: you can add aws-sdk-dynamodb
- Installation: or aws-sdk-core gem in your
- Usage: To create a model that uses aws-record features, simply include the provided

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-record-ruby/blob/main/README.md
- README SHA: c3b5a79cfbef09a4c3f58bdd945a7182b66e5687
- Manifests: Gemfile
- Sampled source files: lib/aws-record.rb, lib/aws-record/record.rb, lib/aws-record/record/attribute.rb, lib/aws-record/record/attributes.rb
- Git tree state: captured
- Evidence fingerprint: af7ee833bbf7c1341534d4c4996b82df3717368bd150a5ef7093d5e29ed55b44

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
