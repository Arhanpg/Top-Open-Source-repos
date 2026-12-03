# SAP/cf-cli-java-plugin

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/cf-cli-java-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:25:16+00:00

## Project purpose

This plugin for the Cloud Foundry Command Line provides convenience utilities to work with Java applications deployed on Cloud Foundry by the SapMachine team.

## Why this project is used

Cloud Foundry CLI Plugin to troubleshoot Java apps

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Go, Shell, Java, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: black, click, code.cloudfoundry.org/bytefmt, code.cloudfoundry.org/cli, code.cloudfoundry.org/jsonry, code.cloudfoundry.org/tlsconfig, colorama, flake8, github.com/SermoDigital/jose, github.com/blang/semver/v4, github.com/bmatcuk/doublestar, github.com/charlievieth/fs, github.com/cloudfoundry/bosh-cli, github.com/cloudfoundry/bosh-utils, github.com/cppforlife/go-patch, github.com/fatih/color, github.com/google/shlex, github.com/google/uuid, github.com/jessevdk/go-flags, github.com/kr/pretty, github.com/lithammer/fuzzysearch, github.com/lunixbochs/vtclean, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mattn/go-runewidth, github.com/rivo/uniseg, github.com/rogpeppe/go-internal, github.com/simonleung8/flags, github.com/sirupsen/logrus, github.com/stretchr/testify, github.com/vito/go-interact, golang.org/x/crypto, golang.org/x/sys, golang.org/x/term, golang.org/x/text, gopkg.in/check.v1, gopkg.in/cheggaaa/pb.v1, gopkg.in/yaml.v2, isort, pytest, pytest-html, pytest-xdist, python-Levenshtein, pyyaml, tabulate
- Build/package tools: Go module manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/cmd.go, .github/workflows/build.py, .github/workflows/generate_plugin_repo.py, .github/workflows/test_release_workflow.py

## Setup and usage

- Installation via CF Community Repository: Make sure you have the CF Community plugin repository configured (or add it via
- Installation via CF Community Repository: cf add-plugin-repo CF-Community http://plugins.cloudfoundry.org)
- Installation via CF Community Repository: Trigger installation of the plugin via
- Installation via CF Community Repository: cf install-plugin java
- Installation via CF Community Repository: The releases in the community repository are older than the actual releases on GitHub, that you can install manually, so
- Installation via CF Community Repository: we recommend the manual installation.
- Manual Installation: Download the latest release from GitHub.
- Manual Installation: To install a new version of the plugin, run the following:

## Limitations and caveats

- Security Note on --args: The --args parameter passes values directly into remote shell commands via cf ssh. This is by design to support
- Security Note on --args: shell features like environment variable expansion and piping. **Do not pass untrusted input to --args** — treat it
- Security Note on --args: with the same caution as a shell command.
- Limitations: Some commands depend on writable filesystem space inside the application container. In particular, cf java heap-dump,
- Limitations: cf java asprof-stop, and cf java jfr-stop first create a file in the container, then stream that file back over SSH,
- Limitations: and finally remove it again unless the --keep flag is set.
- Limitations: The available container filesystem space is controlled by the Cloud Foundry landscape configuration and may be limited.
- Limitations: Heap dumps can be large, roughly scaling with heap usage, and profile files can also grow substantially depending on

## Evidence and provenance

- README: https://github.com/SAP/cf-cli-java-plugin/blob/master/README.md
- README SHA: 14b0894a036f2c7ae961d80d29d9608fdcd6820e
- Manifests: go.mod, Makefile, test/pyproject.toml, test/requirements.txt
- Sampled source files: cmd/cmd.go, .github/workflows/build.py, .github/workflows/generate_plugin_repo.py, .github/workflows/test_release_workflow.py
- Git tree state: captured
- Evidence fingerprint: 0fe0efef2370ccd28cd3e7cb36ae70006de186ed6ac82bbee0a6f53cf725a095

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
