---
repository: grafana/grafana
url: https://github.com/grafana/grafana
category: devops-cloud-infrastructure
subcategory: observability
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod, root AGPL-3.0 LICENSE and dashboard/alerting feature descriptions inspected
---

# grafana/grafana

**GitHub:** [https://github.com/grafana/grafana](https://github.com/grafana/grafana)  
**Category:** DevOps, cloud and infrastructure / observability dashboards  
**Default branch:** `main`  
**Audit status:** Manual static review of the observability platform, Go workspace, dashboard/data-source architecture and license. No Grafana server, data source or alert rule was configured.

## Technology stack

- **Backend:** Go; root `go.mod` declares Go 1.27.4 in the inspected source snapshot.
- **Frontend:** TypeScript/JavaScript application with a plugin-oriented UI and visualization framework.
- **Data sources:** Pluggable connectors query metrics, logs, traces and other data systems.
- **Core services:** Dashboard management, visualization panels, Explore workflows, alerting, notifications, query/data-source APIs and plugin management.
- **License:** GNU Affero General Public License v3.0 (AGPL-3.0) for the root repository source. Commercial/enterprise distributions may include separately licensed features.

## Core features

- Queries and visualizes observability data regardless of the system in which it is stored.
- Builds interactive dashboards with panels, variables, reusable views and sharing workflows.
- Supports ad-hoc exploration and drill-down across metrics and logs.
- Provides alert-rule creation, evaluation and notification routing to external channels.
- Supports mixed data sources in the same dashboard and per-query data-source selection.
- Extends through data-source, panel and application plugins.

## Why and how it is useful

Grafana is useful for building a shared observability interface across multiple monitoring and telemetry backends. It lets engineers correlate metrics, logs and other signals through dashboards and Explore workflows, while alerting can notify teams when defined conditions occur.

## Evidence and verification status

- [Upstream README](https://github.com/grafana/grafana/blob/main/README.md)
- [Go module](https://github.com/grafana/grafana/blob/main/go.mod)
- [LICENSE](https://github.com/grafana/grafana/blob/main/LICENSE)
- [Official documentation](https://grafana.com/docs/grafana/latest/)
- Verified: monitoring/dashboard capabilities, mixed data source model, alerting, Go version and AGPL-3.0 root license.
- **License caveat:** The inspected repository root LICENSE is AGPL-3.0. Grafana's commercial/Enterprise features and distributions may have additional terms; distinguish the open-source source tree from a paid product or separately licensed component before redistribution or hosted use.
- **Security caveat:** Dashboards can reveal sensitive operational data and data-source credentials. Restrict organization/team permissions, secret access, plugin installation and public dashboard exposure.
- Not verified: data-source query correctness, alert delivery, plugin compatibility, multi-tenant isolation, performance or production security.
