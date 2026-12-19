# GoogleCloudPlatform/chef-google-compute

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/chef-google-compute
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:47:41+00:00

## Project purpose

This cookbook provides the built-in types and services for Chef to manage Google Cloud Compute resources, as native Chef types.

## Why this project is used

This cookbook provides the built-in types and services for Chef to manage Google Cloud Compute resources, as native Chef types.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: libraries/__init__.rb, libraries/google/compute/network/base.rb, libraries/google/compute/network/delete.rb, libraries/google/compute/network/get.rb

## Setup and usage

No setup information established.

## Limitations and caveats

- scope instead: https://www.googleapis.com/auth/cloud-platform.: gcompute_backend_bucket 'be-bucket-connection' do
- scope instead: https://www.googleapis.com/auth/cloud-platform.: bucket_name 'backend-bucket-test'
- scope instead: https://www.googleapis.com/auth/cloud-platform.: description 'A BackendBucket to connect LNB w/ Storage Bucket'
- scope instead: https://www.googleapis.com/auth/cloud-platform.: project ENV['PROJECT'] # ex: 'my-test-project'

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/chef-google-compute/blob/master/README.md
- README SHA: c0d98580a914f30b272fc851bbb645bf3f858aaf
- Manifests: Gemfile
- Sampled source files: libraries/__init__.rb, libraries/google/compute/network/base.rb, libraries/google/compute/network/delete.rb, libraries/google/compute/network/get.rb
- Git tree state: captured
- Evidence fingerprint: 7debead4d392dd9d04d52e71dc84f5def01399526ee949eb77998a599ccbac75

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
