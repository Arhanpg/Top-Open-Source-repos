# Azure/WALinuxAgent

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/WALinuxAgent
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:40:42+00:00

## Project purpose

The list of distros we officially support is maintained at: Linux distributions supported by Azure. Our daily automation tests most of these distributions. The Agent can be used on other distributions as well, but development, testing and support for those are done by the open source community. This repo contains community-driven support for some distributions which are not officially supported by Azure.

## Why this project is used

Microsoft Azure Linux Guest Agent

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: distro, passlib, pyasn1
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __main__.py, azurelinuxagent/daemon/main.py, tests_e2e/orchestrator/lib/agent_junit.py, tests_e2e/orchestrator/lib/agent_test_loader.py

## Setup and usage

- Installation: Installing via your distribution's package repository is the only method that is supported.
- Installation: You can install from source for more advanced options, such as installing to a custom location or creating
- Installation: custom images. Installing from source, though, may override customizations done to the Agent by your
- Installation: distribution, and is meant only for advanced users. We provide very limited support for this method.
- Installation: To install from source, you can use **setuptools**:
- Installation: sudo python setup.py install --register-service
- Installation: sudo python3 setup.py install --register-service
- Installation: You can view more installation options by running:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/WALinuxAgent/blob/master/README.md
- README SHA: 2b2f0cd409d62d090a1415a4f5347ba7895271a1
- Manifests: requirements.txt, setup.py, tests/python_eol/Dockerfile, tests_e2e/GuestAgentDcrTestExtension/Makefile, tests_e2e/orchestrator/docker/Dockerfile
- Sampled source files: __main__.py, azurelinuxagent/daemon/main.py, tests_e2e/orchestrator/lib/agent_junit.py, tests_e2e/orchestrator/lib/agent_test_loader.py
- Git tree state: captured
- Evidence fingerprint: 4ebec4941553386809bcd52571d03a30617f39649e2e0d3f93d42f0e004106e5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
