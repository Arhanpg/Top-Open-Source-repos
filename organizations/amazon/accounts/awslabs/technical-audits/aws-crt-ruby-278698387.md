# awslabs/aws-crt-ruby

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-crt-ruby
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:15:43+00:00

## Project purpose

The AWS Common Runtime (CRT) for Ruby provides Ruby bindings to native CRT libraries. It includes accelerated CRC32, CRC32C, and CRC64NVME checksums, and AWS request signing with SigV4, SigV4a, and SigV4 for S3 Express.

## Why this project is used

The AWS Common Runtime (CRT) for Ruby provides Ruby bindings to native CRT libraries. It includes accelerated CRC32, CRC32C, and CRC64NVME checksums, and AWS request signing with SigV4, SigV4a, and SigV4 for S3 Express.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration, Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: gems/aws-crt/lib/aws-crt.rb, gems/aws-crt/lib/aws-crt/auth/credentials.rb, gems/aws-crt/lib/aws-crt/auth/signable.rb, gems/aws-crt/lib/aws-crt/auth/signer.rb

## Setup and usage

- Installation: AWS CRT bindings are available from RubyGems as the aws-crt gem.
- Installation: Install the gem directly:
- Installation: Or add it to your Gemfile:
- Installation: gem 'aws-crt', '~> 0'
- Installation: When installed alongside the AWS SDK for Ruby, aws-crt provides native CRC32C and CRC64NVME checksum implementations.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-crt-ruby/blob/main/README.md
- README SHA: f5186dd03c14cdf668fcd8af6604e2b55013887d
- Manifests: Gemfile, docker-images/manylinux2014-aarch64-ruby/Dockerfile, docker-images/manylinux2014-i686-ruby/Dockerfile, docker-images/manylinux2014-x64-ruby/Dockerfile
- Sampled source files: gems/aws-crt/lib/aws-crt.rb, gems/aws-crt/lib/aws-crt/auth/credentials.rb, gems/aws-crt/lib/aws-crt/auth/signable.rb, gems/aws-crt/lib/aws-crt/auth/signer.rb
- Git tree state: captured
- Evidence fingerprint: 58841923bbdaca2a1c11bde31471dfce124f41d3b0ce5d78fa0304c0f8006875

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
