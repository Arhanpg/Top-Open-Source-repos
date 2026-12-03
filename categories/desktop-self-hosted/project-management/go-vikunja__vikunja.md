---
repository: go-vikunja/vikunja
url: https://github.com/go-vikunja/vikunja
category: desktop-self-hosted
subcategory: project-management
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, go.mod, root AGPL-3.0-or-later license and desktop GPL license inspected
---

# go-vikunja/vikunja

**GitHub:** [https://github.com/go-vikunja/vikunja](https://github.com/go-vikunja/vikunja)  
**Category:** Desktop and self-hosted software / task and project management  
**Default branch:** `main`  
**Audit status:** Manual static review of the self-hosted task manager, Go backend manifest, desktop application boundary and licenses. No Vikunja server or client was deployed.

## Technology stack

- **Backend:** Go; inspected module path `code.vikunja.io/api`, Go 1.27.0.
- **Frontend:** Separate web frontend plus desktop client code under `desktop/`.
- **Application structure:** API server, frontend, configuration, migration, build and deployment tooling.
- **Deployment:** Self-hosted server, Docker and hosted Vikunja Cloud are documented.
- **License:** Most repository source is AGPL-3.0-or-later; the `desktop/` directory is GPL-3.0-or-later. Unsplash background imagery has separate Unsplash terms.

## Core features

- Self-hosted task manager for personal and team task/project workflows.
- Offers a web application, API and desktop client.
- Includes hosted try/demo and cloud options as well as self-hosted installation.
- Provides administration and productivity capabilities through the application and its Pro offering.
- Publishes API documentation and build/test/development instructions.

## Why and how it is useful

Vikunja is useful for people or teams who want to manage tasks and projects on infrastructure they control. The self-hosted server and API can be integrated with other tools, while web and desktop clients provide access across devices.

## Evidence and verification status

- [Upstream README](https://github.com/go-vikunja/vikunja/blob/main/README.md)
- [Go module](https://github.com/go-vikunja/vikunja/blob/main/go.mod)
- [Root AGPL-3.0-or-later LICENSE](https://github.com/go-vikunja/vikunja/blob/main/LICENSE)
- [Desktop GPL-3.0-or-later license](https://github.com/go-vikunja/vikunja/blob/main/desktop/LICENSE)
- Verified: Go version/module, server/web/desktop structure, hosted/self-hosted options and explicit component-level licensing.
- **License caveat:** Do not assume the entire repository is governed by one license: root code is AGPL-3.0-or-later, desktop code is GPL-3.0-or-later, and included Unsplash images have separate terms.
- **Product boundary:** Hosted Vikunja Cloud and Vikunja Pro have separate service/feature arrangements from the open-source self-hosted code.
- Not verified: task synchronization, access controls, API correctness, upgrade safety, performance or deployment security.
