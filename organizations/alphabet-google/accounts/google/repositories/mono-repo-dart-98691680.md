# google/mono_repo.dart

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/mono_repo.dart](https://github.com/google/mono_repo.dart)
- Default branch: master
- README: [Open upstream README](https://github.com/google/mono_repo.dart/blob/master/README.md)
- README blob SHA: eda0e0ee9e9ee384ecd4d6764e9eb4b2dfd90165
- README bytes captured: 9162
- README truncated at capture limit: False
- Repository ID: 98691680
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Allows easy management of repositories with multiple Dart packages

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T00:55:01+00:00

### Short excerpt (up to 300 words)

> Manage multiple [Dart packages]

### README headings

- Installation
- Running
- Configuration
- Repo level configuration
- Enabled GitHub actions - https://docs.github.com/actions
- If you have no configuration, you can set the value to `true` or just leave it
- empty.
- Adds a job that runs `mono_repo generate --validate` to check that everything
- is up to date. You can specify the value as just `true` or give a `stage`
- you'd like this job to run in.
- Use this key to merge stages across packages to create fewer jobs
- When using `test_with_coverage`, this setting configures the service that
- results are uploaded to.
- Note: you can configure both options, but this would be unusual.
- Note: you can configure this key with no values, to just generate the files
- locally. This may be to enable other, custom processing.
- https://coveralls.io/ - the default
- https://codecov.io/ – the other option
- NOTE: `CODECOV_TOKEN` must be populated in your GitHub actions secrets
- Adding a package config
- Generating `.github/dependabot.yml`
- `mono_pkg.yaml` example
- Every entry must be associated with at least one SDK version – corresponding
- to the Dart SDK version or the Flutter framework version, depending on the
- type of package. It can be specified at the top-lever as a single value or
- an array. Alternatively, you can specify the SDK version(s) within each job.
- Mono_repo and Dependabot

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Manage multiple [Dart packages]

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Dart | 263,496 |
| Shell | 2,869 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: BSD-3-Clause
- Stars at capture: 169
- Forks at capture: 36
- Last updated: 2026-10-15T22:43:58Z
- Last pushed: 2026-11-01T13:33:02Z
- Topics: dartlang, monorepo, monorepository, repository

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/mono_repo.dart)
- [README](https://github.com/google/mono_repo.dart/blob/master/README.md)
- [Issues](https://github.com/google/mono_repo.dart/issues)
- [Releases](https://github.com/google/mono_repo.dart/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
