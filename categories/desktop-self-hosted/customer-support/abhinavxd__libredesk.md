---
repository: abhinavxd/libredesk
url: https://github.com/abhinavxd/libredesk
category: desktop-self-hosted
subcategory: customer-support
discovery_date: 2026-12-18
audit_status: batch2_verified
audit_date: 2026-12-18
verification_scope: Current README, AGPL-3.0 LICENSE, SECURITY.md, Go module manifest, OIDC/session implementation and conversation authorization implementation inspected
---

# abhinavxd/libredesk

**GitHub:** [https://github.com/abhinavxd/libredesk](https://github.com/abhinavxd/libredesk)  
**Category:** Desktop and self-hosted software / customer support  
**Default branch:** `main`  
**Repository metadata at review:** 5,427 stars; 503 forks; latest push 2026-12-18; AGPL-3.0 licence.  
**Audit status:** New discovery; manual static review of the helpdesk product scope, Go dependencies, OIDC/session management and permission checks. No instance was deployed and no login or inbound message flow was tested.

## Technology stack

- **Backend:** Go 1.27.5 in the inspected go.mod.
- **Data services:** PostgreSQL and Redis are represented in the runtime dependencies and deployment examples.
- **Authentication:** OIDC provider discovery, OAuth2 integration and Redis-backed session storage.
- **Frontend:** Web UI under frontend/apps/main with JavaScript/Vue-oriented authentication views.
- **Product integrations:** Email, live chat, WhatsApp, webhooks, AI assistants/copilots and knowledge base workflows described in the README.
- **License:** GNU Affero General Public License v3.0 (AGPL-3.0).

## Core features

- Shared support inbox for email, live chat and WhatsApp.
- Team assignment, tags, conversation search, statuses and custom attributes.
- Searchable multilingual help center and AI-assisted live chat/agent copilot.
- Automation rules, macros, assignment, SLAs, CSAT and agent analytics.
- Role-based permissions, SSO/OIDC, activity logs, APIs and webhooks.
- Self-hosted delivery with application, PostgreSQL and Redis services.

## Source-level review observations

- The authentication implementation uses a 64-character session identifier and a Redis-backed session store with a default nine-hour lifetime.
- Session cookies are marked HttpOnly and SameSite=Lax; the Secure attribute is configurable through the SecureCookies setting. Production deployments should set this explicitly behind HTTPS.
- OIDC provider setup uses a custom SSRF-controlled HTTP client. The project documents an optional SSRF guard for deployments where outbound URLs could be influenced by untrusted parties.
- Conversation authorization requires base conversation-read permission plus an appropriate assignment, team, unassigned or read-all permission. Media access has a separate messages-read check.
- The SECURITY.md describes the product as self-hosted and single-tenant: admins/agents are trusted internal staff, while live-chat widget input and inbound email are untrusted. It explicitly cautions against treating admin roles as a mutually distrusting tenant boundary.

## Why and how it is useful

LibreDesk is a self-hosted customer-support/helpdesk platform for organizations that want shared inboxes, live chat and WhatsApp handling with integrated automation, knowledge-base assistance and role-based access controls.

## Limitations and caveats

- **Single-tenant trust model:** Do not assume the admin/agent permission layer provides isolation between hostile tenants or hostile administrators. The documented threat model trusts internal agents and admins.
- **Cookie security:** The Secure cookie flag is configurable; set it explicitly for production HTTPS deployments and verify proxy/TLS behavior.
- **Inbound content:** Live-chat and inbound-email data are untrusted. Sanitize/render safely, rate-limit and bound attachment sizes and parsing work.
- **SSRF:** Admin-configured OIDC, webhook and provider URLs are treated differently from untrusted URLs in the threat model. Enable the documented SSRF guard for any architecture where these URLs can be supplied by untrusted parties.
- **AGPL-3.0:** Network deployment of modified versions has source-disclosure obligations; review the full licence before hosting modified versions.
- No confirmed vulnerability was established by the selected static review.

## Evidence and review boundary

- [README](https://github.com/abhinavxd/libredesk/blob/main/README.md)
- [AGPL-3.0 LICENSE](https://github.com/abhinavxd/libredesk/blob/main/LICENSE)
- [Security policy and threat model](https://github.com/abhinavxd/libredesk/blob/main/SECURITY.md)
- [Go module manifest](https://github.com/abhinavxd/libredesk/blob/main/go.mod)
- [OIDC and session authentication](https://github.com/abhinavxd/libredesk/blob/main/internal/auth/auth.go)
- [Conversation authorization](https://github.com/abhinavxd/libredesk/blob/main/internal/authz/authz.go)

No build, test, Docker deployment, PostgreSQL/Redis service, OIDC login, WhatsApp integration, live-chat request, inbound email, load test or security audit was performed.
