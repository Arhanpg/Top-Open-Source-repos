# aws/aws-actiondispatch-dynamodb-ruby

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-actiondispatch-dynamodb-ruby
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:49:15+00:00

## Project purpose

This gem contains an ActionDispatch AbstractStore implementation that uses Amazon DynamoDB as a session store, allowing access to sessions from other applications and devices.

## Why this project is used

This gem contains an ActionDispatch AbstractStore implementation that uses Amazon DynamoDB as a session store, allowing access to sessions from other applications and devices.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/action_dispatch/session/dynamo_db_store.rb, lib/aws-actiondispatch-dynamodb.rb, lib/generators/dynamo_db/session_store_config/session_store_config_generator.rb, lib/generators/dynamo_db/session_store_migration/session_store_migration_generator.rb

## Setup and usage

- Installation: Add this gem to your Rails project's Gemfile:
- Installation: gem 'aws-sdk-rails', '~> 5'
- Installation: gem 'aws-actiondispatch-dynamodb', '~> 2'
- Installation: Then run bundle install.
- Installation: This gem also brings in the following AWS gems:
- Installation: * aws-sessionstore-dynamodb -> aws-sdk-dynamodb
- Installation: You will have to ensure that you provide credentials for the SDK to use. See the
- Installation: latest AWS SDK for Ruby Docs

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-actiondispatch-dynamodb-ruby/blob/main/README.md
- README SHA: db31f1b5798732746c4da8e4e67c098b6322a964
- Manifests: Gemfile
- Sampled source files: lib/action_dispatch/session/dynamo_db_store.rb, lib/aws-actiondispatch-dynamodb.rb, lib/generators/dynamo_db/session_store_config/session_store_config_generator.rb, lib/generators/dynamo_db/session_store_migration/session_store_migration_generator.rb
- Git tree state: captured
- Evidence fingerprint: 277c2de12c5ee690942cb3770bc5e3eabbaf5a1e7c5750ea32ee9f1a3064c9ee

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
