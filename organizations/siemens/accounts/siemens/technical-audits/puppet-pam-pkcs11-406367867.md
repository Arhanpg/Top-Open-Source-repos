# siemens/puppet-pam_pkcs11

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/puppet-pam_pkcs11
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:45:57+00:00

## Project purpose

This project is a Puppet module to manage *pam_pkcs11*, a PAM module developed as part of the [OpenSC project] for advanced authentication with smart cards and other PKCS #11 cryptographic modules.

## Why this project is used

A Puppet module to manage pam_pkcs11

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby, Puppet, HTML, Dockerfile, Pascal
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration, Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: spec/acceptance/init_spec.rb, spec/spec_helper.rb, spec/spec_helper_acceptance.rb, spec/unit/classes/config_spec.rb

## Setup and usage

- Usage: The base pam_pkcs11 class is the *primary point of entry* for this module.
- Usage: This class should be declared with its parameters defined as appropriate to the
- Usage: deployment environment.
- Usage: The sub-class pam_pkcs11::pkcs11_eventmgr provides a supplementary interface
- Usage: to configure the pkcs11_eventmgr(1) session lock daemon. It will be enabled
- Usage: via the pam_pkcs11::manage_pkcs11_eventmgr parameter.

## Limitations and caveats

- Limitations: Please see the disclaimer of liability in the LICENSE file.
- Operating system compatibility: Although no guarantees can be made, this module is designed to work on the
- Operating system compatibility: following operating systems:
- Operating system compatibility: * Red Hat Enterprise Linux 6 and 7
- Operating system compatibility: * Scientific Linux 6 and 7
- Operating system compatibility: * Oracle Linux 6 and 7
- Operating system compatibility: * Ubuntu 18.04, 20.04, and 22.04
- Operating system compatibility: * SUSE Linux Enterprise Server 12 and 15

## Evidence and provenance

- README: https://github.com/siemens/puppet-pam_pkcs11/blob/main/README.md
- README SHA: 83fc1c94e9366314d43aa248864986664e684293
- Manifests: Gemfile, .devcontainer/Dockerfile
- Sampled source files: spec/acceptance/init_spec.rb, spec/spec_helper.rb, spec/spec_helper_acceptance.rb, spec/unit/classes/config_spec.rb
- Git tree state: captured
- Evidence fingerprint: 90d7de78f210b2155a4c7c30f5372f01f9e032e8659dd8d96a2535799a36bf43

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
