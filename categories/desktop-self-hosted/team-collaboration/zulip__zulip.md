---
repository: zulip/zulip
url: https://github.com/zulip/zulip
category: desktop-self-hosted
subcategory: team-collaboration
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, Apache-2.0 LICENSE and backend/frontend service dependencies inspected
---

# zulip/zulip

**GitHub:** [https://github.com/zulip/zulip](https://github.com/zulip/zulip)  
**Category:** Desktop and self-hosted software / team chat and collaboration  
**Default branch:** `main`  
**Audit status:** Manual static review of the team-chat platform, Python/JVM/backend dependencies, frontend workspace and license. No Zulip server or chat migration was deployed.

## Technology stack

- **Backend:** Python 3.10+ and Django 5.2.
- **Database/cache:** PostgreSQL, Redis and memcached integrations.
- **Messaging/realtime:** RabbitMQ and Tornado-based server-to-client push infrastructure.
- **Frontend:** JavaScript/TypeScript web application with package/workspace tooling.
- **Additional services:** Email, file uploads/object storage, LDAP, SAML, OAuth, push notifications and API bindings are represented in the dependency groups.
- **License:** Apache-2.0 for the main project, with third-party notices and component licenses handled separately.

## Core features

- Open-source team chat application with topic-based threaded conversations.
- Designed for both live chat and asynchronous discussions, combining channel organization with topic threads.
- Supports self-hosted deployment, user and organization management, integrations and bots.
- Includes APIs and client bindings for automation and integration with development workflows.
- Provides internationalization, mobile notifications, link previews and file sharing.
- README positions the product as suitable for distributed teams and open-source communities.

## Why and how it is useful

Zulip is useful for teams that want organized conversations that remain navigable over time. Topic-based threading is intended to keep multiple discussions within a channel distinct, while the self-hosted option gives an organization control over its chat service and stored content.

## Evidence and verification status

- [Upstream README](https://github.com/zulip/zulip/blob/main/README.md)
- [Python project metadata](https://github.com/zulip/zulip/blob/main/pyproject.toml)
- [Apache-2.0 LICENSE](https://github.com/zulip/zulip/blob/main/LICENSE)
- [Self-hosting documentation](https://zulip.readthedocs.io/en/latest/production/install.html)
- Verified: topic-threaded model, Python/Django requirement, PostgreSQL/Redis/RabbitMQ dependencies, integration categories and Apache-2.0 license.
- **Deployment caveat:** Zulip is a full multi-service application; production hosting requires PostgreSQL, Redis, RabbitMQ and other configured services, along with mail delivery, backups and upgrades.
- **License caveat:** Apache-2.0 applies to the main source; review third-party notices and bundled components separately before redistributing a built image or modified distribution.
- Not verified: deployment, message delivery behavior, federation/integrations, permission model, scalability, performance or production security.
