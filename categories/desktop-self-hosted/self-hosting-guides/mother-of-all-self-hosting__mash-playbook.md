---
repository: mother-of-all-self-hosting/mash-playbook
url: https://github.com/mother-of-all-self-hosting/mash-playbook
category: desktop-self-hosted
subcategory: self-hosting-guides
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, supported-services catalogue, ansible.cfg, REUSE.toml and AGPL license inspected
---

# mother-of-all-self-hosting/mash-playbook

**GitHub:** [https://github.com/mother-of-all-self-hosting/mash-playbook](https://github.com/mother-of-all-self-hosting/mash-playbook)  
**Category:** Desktop and self-hosted software / Ansible playbook for self-hosting  
**Default branch:** `main`  
**Audit status:** Manual static review of the Ansible playbook, containerized service catalogue, configuration and REUSE license metadata. No Ansible play, Docker deployment or service upgrade was executed.

## Technology stack

- **Automation:** Ansible playbook and roles.
- **Container runtime:** Docker containers for the supported self-hosted services.
- **Configuration:** YAML inventories, per-service components/roles, environment settings and Ansible configuration.
- **Host support:** README says the playbook targets multiple Linux distributions and CPU architectures.
- **Service catalogue:** Generated documentation lists supported FOSS services and links to each component's setup guide.
- **License:** AGPL-3.0-or-later is the default SPDX license in `REUSE.toml`; explicit per-file annotations and license files can override that default (for example CC0-1.0 for specified generated/non-copyrightable files).

## Core features

- Automates deployment and maintenance of a large collection of self-hosted services as Docker containers.
- Uses Ansible for initial setup, upgrades and common maintenance tasks.
- Organizes each service as a component with its own configuration, dependencies and documentation.
- Provides a generated supported-services index covering software such as databases, wikis, communication platforms, media services and developer tools.
- Supports a mix-and-match self-hosted stack on a user's own server.
- Maintainers document backward-incompatible changes and ask operators to review the changelog when upgrading.

## Why and how it is useful

MASH is useful for users who want to operate multiple self-hosted services without writing each Docker/Ansible deployment from scratch. It centralizes host configuration and service-specific deployment roles, while still allowing operators to select only the services they need.

## Evidence and verification status

- [Upstream README](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/README.md)
- [Supported services catalogue](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/supported-services.md)
- [Ansible configuration](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/ansible.cfg)
- [REUSE license metadata](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/REUSE.toml)
- [LICENSE](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/LICENSE)
- Verified: Ansible/Docker model, supported-service index, multi-distribution/architecture positioning, upgrade warning and REUSE licensing metadata.
- **Upgrade caveat:** README says the playbook evolves with occasional backward-incompatible changes. Review `CHANGELOG.md`, `VERSIONS.md` and service-specific migration notes before applying updates to a production host.
- **License caveat:** This project uses REUSE per-file licensing. AGPL-3.0-or-later is the default, but individual files may carry explicit exceptions; consult their SPDX headers and `LICENSES/` directory before reusing a particular component.
- **Operational caveat:** Ansible playbooks can modify host configuration, create network services and manage secrets. Review inventory, privilege escalation, firewall rules, exposed ports, volumes, backups and upgrade order before running.
- Not verified: playbook idempotency, supported service versions, host compatibility, backup/restore, security hardening or production deployment.
