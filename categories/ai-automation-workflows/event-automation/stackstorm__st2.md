---
repository: StackStorm/st2
url: https://github.com/StackStorm/st2
category: ai-automation-workflows
subcategory: event-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, requirements.txt, fixed-requirements.txt and Apache-2.0 LICENSE inspected
---

# StackStorm/st2

**GitHub:** [https://github.com/StackStorm/st2](https://github.com/StackStorm/st2)  
**Category:** AI automation and workflow systems / event-driven operations automation  
**Default branch:** `master`  
**Audit status:** Manual static review of the sensor/trigger/action/rule architecture, Python dependencies and license. No StackStorm deployment or remediation workflow was executed.

## Technology stack

- **Backend:** Python services and plugin ecosystem; root README historically documents Python 3.6/3.8 badges, while current generated requirements include newer dependency pins. Confirm the supported Python matrix for the exact release before installation.
- **Core services:** API, authentication, client, reactor, stream, common libraries and action runner components are separated into repository modules.
- **Event processing:** Sensors, triggers, rules, workflows and actions form the central automation model.
- **Dependencies / infrastructure:** RabbitMQ/AMQP, MongoDB, Redis, eventlet/gevent, Gunicorn, WebOb, Jinja2 and JSON Schema appear in the current requirements; external auth/RBAC plugins are also referenced.
- **Packaging:** Generated and fixed requirements files; the repository contains Pants build configuration and Debian/RPM packaging support.
- **License:** Apache-2.0.

## Core features

- Integrates services and infrastructure through sensors (inbound events) and actions (outbound operations).
- Maps event triggers to actions or workflows using declarative rules and payload matching.
- Supports scheduled, webhook, monitoring and integration triggers.
- Provides generic actions such as SSH and HTTP requests, plus integrations for platforms such as Docker, OpenStack, Puppet and operational monitoring tools.
- Supports automated troubleshooting, infrastructure remediation and continuous deployment scenarios.
- Stores automation content as code so rules, workflows and actions can be version-controlled and shared through StackStorm Exchange.

## Why and how it is useful

StackStorm is useful for event-driven IT operations automation where alerts and infrastructure events should trigger diagnostics, remediation and communication workflows. It is especially relevant to SRE, DevOps and infrastructure teams that need human escalation, rule-based controls and reusable operational runbooks. It is not primarily a no-code business workflow tool or an LLM-native agent framework.

## Evidence and verification status

- [Upstream README](https://github.com/StackStorm/st2/blob/master/README.md)
- [Generated requirements](https://github.com/StackStorm/st2/blob/master/requirements.txt)
- [Fixed requirements](https://github.com/StackStorm/st2/blob/master/fixed-requirements.txt)
- [LICENSE](https://github.com/StackStorm/st2/blob/master/LICENSE)
- Verified: architecture concepts, service modules, dependency set and Apache-2.0 license.
- **Compatibility caveat:** The README's Python badges are older than several packages now present in the requirements. Validate the installation instructions and exact supported Python/runtime matrix for the selected StackStorm release; do not infer support merely from dependency resolver success.
- **Security caveat:** Actions can execute scripts, make SSH/HTTP calls and modify infrastructure. Treat action packs, credentials, RBAC, audit logs and execution isolation as critical controls.
- Not verified: install, service compatibility, sensor delivery guarantees, workflow retry behavior, action-pack quality, remediation safety or operational throughput.
