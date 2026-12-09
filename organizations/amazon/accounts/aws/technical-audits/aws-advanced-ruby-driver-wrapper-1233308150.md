# aws/aws-advanced-ruby-driver-wrapper

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-advanced-ruby-driver-wrapper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:30:24+00:00

## Project purpose

The **AWS Advanced Ruby Driver Wrapper** is complementary to an existing Ruby database driver and aims to extend the functionality of the driver to enable applications to take full advantage of the features of clustered databases such as Amazon Aurora. In other words, the AWS Advanced Ruby Driver Wrapper does not connect directly to any database, but enables support of AWS and Aurora functionalities on top of an underlying Ruby driver of the user's choice. This approach enables service-specific enhancements without requiring users to change their workflow with their existing Ruby drivers and tooling.

## Why this project is used

The AWS Advanced Ruby Driver Wrapper is complementary to existing Ruby drivers and adapters and allows an application to take advantage of the features of clustered databases such as Amazon Aurora.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby, Java, PLpgSQL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file, Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/aws_advanced_ruby_driver_wrapper.rb, lib/aws_advanced_ruby_driver_wrapper/active_record/aws_action_cable_postgresql_support.rb, lib/aws_advanced_ruby_driver_wrapper/active_record/aws_connection_handler.rb, lib/aws_advanced_ruby_driver_wrapper/active_record/aws_mysql2_adapter.rb

## Setup and usage

- Installation: Add this line to your application's Gemfile:
- Installation: gem 'aws_advanced_ruby_driver_wrapper'
- Installation: For MySQL users, also install one of the underlying drivers:
- Getting Started: The wrapper registers three ActiveRecord adapters — aws_mysql2, aws_trilogy and aws_postgresql — that are drop-in replacements for the standard mysql2, trilogy and postgresql adapters.
- Getting Started: Require the appropriate entry point for your database:
- Quick start: 1. Download or copy SKILL.md from the latest release, or the whole skills/ruby-wrapper-configuration-assistant folder. The copy on main can describe changes that aren't released yet; it marks them [Unreleased], and the AI won't recommend them for a released gem version.
- Quick start: 2. Add it to your AI tool:
- Quick start: - **Tools that support Agent Skills** (Kiro, Cursor, Claude Code, GitHub Copilot in VS Code, and others): copy the ruby-wrapper-configuration-assistant folder (or create a folder with that name and save SKILL.md in it) into one of the tool's skills directories. The folder name must match the name field at the top of the file (ruby-wrapper-configura

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-advanced-ruby-driver-wrapper/blob/main/README.md
- README SHA: 2c57f746afbc83e94c0ed716b7923be3539a2d26
- Manifests: Gemfile, spec/integration/host/build.gradle.kts
- Sampled source files: lib/aws_advanced_ruby_driver_wrapper.rb, lib/aws_advanced_ruby_driver_wrapper/active_record/aws_action_cable_postgresql_support.rb, lib/aws_advanced_ruby_driver_wrapper/active_record/aws_connection_handler.rb, lib/aws_advanced_ruby_driver_wrapper/active_record/aws_mysql2_adapter.rb
- Git tree state: captured
- Evidence fingerprint: bff6fa6e7d4ccc99990cfc098b0147f61570e3cdb5aaea50e234975ebf1bd705

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
