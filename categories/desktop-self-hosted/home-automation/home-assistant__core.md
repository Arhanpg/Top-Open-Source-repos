---
repository: home-assistant/core
url: https://github.com/home-assistant/core
category: desktop-self-hosted
subcategory: home-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README.rst, pyproject.toml, Apache-2.0 LICENSE and modular integration architecture inspected
---

# home-assistant/core

**GitHub:** [https://github.com/home-assistant/core](https://github.com/home-assistant/core)  
**Category:** Desktop and self-hosted software / local-first home automation  
**Default branch:** `dev`  
**Audit status:** Manual static review of the Python core, integration model, package requirements and license. No Home Assistant server, device integration or automation was run.

## Technology stack

- **Language/runtime:** Python; the inspected development manifest requires Python 3.14.2+.
- **Application:** Async Python core with a modular integration/component architecture.
- **Connectivity:** Integrations connect home devices, services and protocols; README points to the extensive integration catalogue and developer architecture documentation.
- **Runtime packaging:** Project package `homeassistant`; version 2027.1.0.dev0 in the inspected development manifest.
- **License:** Apache-2.0, with separate notices for bundled/backported components.

## Core features

- Provides open-source home automation designed around local control and privacy.
- Connects devices and services through modular integrations.
- Enables users to build automations, monitor device states and control supported home systems from one interface.
- Provides a local server suitable for a Raspberry Pi or other home server.
- Supports custom integrations and community development through a documented component architecture.
- README links to installation, automation tutorials, documentation and a public demo.

## Why and how it is useful

Home Assistant is useful for consolidating smart-home devices and services under a self-managed automation system. Its modular integration model lets users combine devices from different manufacturers and implement automations while retaining control over their own installation and data.

## Evidence and verification status

- [Upstream README.rst](https://github.com/home-assistant/core/blob/dev/README.rst)
- [Python package metadata](https://github.com/home-assistant/core/blob/dev/pyproject.toml)
- [Apache-2.0 LICENSE](https://github.com/home-assistant/core/blob/dev/LICENSE)
- [Architecture documentation](https://developers.home-assistant.io/docs/architecture/)
- [Integration catalogue](https://www.home-assistant.io/integrations/)
- Verified: repository/default branch, README root filename, modular integration architecture, package version/Python minimum and Apache-2.0 license.
- **Documentation-path caveat:** The repository root documentation is `README.rst`, not `README.md`. The earlier pending status was due to the file-name mismatch; the repository itself is accessible.
- **Version caveat:** The inspected `dev` branch manifest is a development snapshot (2027.1.0.dev0) requiring Python 3.14.2+. Production installs should use the supported stable release and its stated runtime requirements.
- **Privacy caveat:** Local control is a design goal, but individual integrations may communicate with vendor cloud services. Review each integration's data flow and permissions before enabling it.
- Not verified: device compatibility, automation reliability, network isolation, local/cloud behavior for particular integrations or runtime performance.
