# aws/aws-sdk-ruby

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-ruby
- Default branch: version-3
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:44:18+00:00

## Project purpose

The AWS SDK for Ruby is available from RubyGems. With V3 modularization, you should pick the specific AWS service gems to install.

## Why this project is used

The official AWS SDK for Ruby

## Core features

- CRC-32c support for S3 Additional Checksums: CRC-32c support for S3 Additional Checksums
  - Evidence: README.md#Functionality requiring AWS Common Runtime (CRT)

## Technology stack

- Languages: Ruby, Gherkin, Mustache, JavaScript, HTML, Shell, CSS, Java
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: doc-src/templates/default/fulldoc/html/js/app.js, benchmarks/ops_cpu_sec/lib/cases.rb, benchmarks/ops_cpu_sec/lib/https_loopback.rb, benchmarks/ops_cpu_sec/lib/options.rb

## Setup and usage

- Installation: The AWS SDK for Ruby is available from RubyGems. With V3 modularization, you
- Installation: should pick the specific AWS service gems to install.
- Installation: gem 'aws-sdk-s3', '~> 1'
- Installation: gem 'aws-sdk-ec2', '~> 1'
- Installation: Alternatively, the aws-sdk gem contains every available AWS service gem. This
- Installation: gem is very large; it is recommended to use it only as a quick way to migrate
- Installation: from V2 or if you depend on many AWS services.
- Installation: gem 'aws-sdk', '~> 3'

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-ruby/blob/version-3/README.md
- README SHA: 8de101bdba7a1e8cd097cc4e9de47825597c1ce5
- Manifests: Gemfile, benchmarks/ops_cpu_sec/Gemfile
- Sampled source files: doc-src/templates/default/fulldoc/html/js/app.js, benchmarks/ops_cpu_sec/lib/cases.rb, benchmarks/ops_cpu_sec/lib/https_loopback.rb, benchmarks/ops_cpu_sec/lib/options.rb
- Git tree state: captured
- Evidence fingerprint: c9fafaea69c9aff78d85ea2c0ed5943963f093bbf4b131a0f6a7d48574a58fae

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
