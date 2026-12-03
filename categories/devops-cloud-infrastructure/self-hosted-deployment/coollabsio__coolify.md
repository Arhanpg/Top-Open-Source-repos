---
repository: coollabsio/coolify
url: https://github.com/coollabsio/coolify
category: devops-cloud-infrastructure
subcategory: self-hosted-deployment
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, composer.json, package.json and Apache-2.0 LICENSE inspected
---

# coollabsio/coolify

**GitHub:** [https://github.com/coollabsio/coolify](https://github.com/coollabsio/coolify)  
**Category:** DevOps, cloud and infrastructure / self-hosted PaaS  
**Default branch:** `main`  
**Audit status:** Manual static review of the self-hosted deployment platform, PHP/JavaScript manifests, supported resource types and license. No Coolify server, remote host or application deployment was configured.

## Technology stack

- **Backend:** PHP 8.4+ and Laravel 12, with Livewire and supporting Laravel packages.
- **Frontend:** Svelte 5, Vite 8 and Tailwind CSS 4 in the root frontend package manifest.
- **Deployment/runtime:** Docker/Compose-based management of applications, databases and services over SSH.
- **Integrations:** Git providers, container registries, S3-compatible storage, SFTP/SSH, identity providers, SMTP, notifications and monitoring options are referenced in project dependencies/docs.
- **License:** Apache-2.0 in both the Composer project metadata and root LICENSE.

## Core features

- Provides a self-hosted platform for deploying applications, databases and services on user-controlled servers.
- Supports deployment of common application stacks and containerized workloads.
- Provides database/service provisioning, environment configuration, logs, monitoring and backup workflows.
- Uses SSH to manage remote servers and supports Git-based deployment workflows.
- Offers a dashboard for projects, servers, environments, application configuration and resource management.
- Has an optional managed service while retaining a self-hosted open-source deployment model.

## Why and how it is useful

Coolify is useful for developers and small teams who want a Heroku/Vercel-style deployment experience on their own VPS or bare-metal infrastructure. It can centralize deployments, environment variables, databases, storage and operational visibility without requiring each project to build a custom deployment platform.

## Evidence and verification status

- [Upstream README](https://github.com/coollabsio/coolify/blob/main/README.md)
- [Composer dependencies](https://github.com/coollabsio/coolify/blob/main/composer.json)
- [Frontend package manifest](https://github.com/coollabsio/coolify/blob/main/package.json)
- [LICENSE](https://github.com/coollabsio/coolify/blob/main/LICENSE)
- Verified: PaaS positioning, PHP/Laravel version constraints, Svelte/Vite/Tailwind dependencies, application/database/service deployment intent and Apache-2.0 license.
- **Operational caveat:** Coolify manages servers and deployment credentials. Protect the dashboard, SSH keys, environment secrets, Docker socket access and backup destinations; do not expose an admin interface without strong authentication/network controls.
- **Infrastructure caveat:** Self-hosting does not eliminate operational responsibility. Users still need to maintain the host OS, Docker, firewall, storage, database backups, TLS and disaster recovery.
- Not verified: successful deployment, provider support, backup restoration, remote server isolation, zero-downtime behavior or production security.
