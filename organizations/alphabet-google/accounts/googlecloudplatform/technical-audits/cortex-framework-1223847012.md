# GoogleCloudPlatform/cortex-framework

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cortex-framework
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:45:32+00:00

## Project purpose

Google Cloud Cortex Framework provides packaged developer tooling, an enterprise orchestration framework, and ready-to-deploy solution content to help you build, validate, and govern your Agentic Data Cloud with best practices when working with BigQuery, Knowledge Catalog, and Gemini.

## Why this project is used

Google Cloud Cortex Framework v7 provides solution accelerators that help you build trusted, high-quality data products ready for advanced analytics and agentic use cases. The framework uses Google Cloud's products including BigQuery, Dataform, Knowledge Catalog, and Gemini Enterprise Agent Platform.

## Core features

- **Orchestration framework:**: **Orchestration framework:**
  - Evidence: README.md#Key solution features
- **Build and deployment:** The build and deployment framework translates declarative YAML configurations (config.yaml and table_settings.yaml) into executable Da: **Build and deployment:** The build and deployment framework translates declarative YAML configurations (config.yaml and table_settings.yaml) into executable Dataform pipelines and active BigQuery datasets through Python CLI tools managed with uv. You can run these CLI tools from local development environments or automated CI/CD pipelines. During compilation, the framework validates source schemas and module metadata, generates Dataform JavaScript and SQLX models alongside declarative data quali
  - Evidence: README.md#Key solution features
- **Dataform workspaces**: Syncs compiled assets directly to Dataform for immediate execution.: **Dataform workspaces**: Syncs compiled assets directly to Dataform for immediate execution.
  - Evidence: README.md#Key solution features
- **Git repositories**: Commits and pushes compiled Dataform workspaces over SSH, HTTPS, or local protocols so GitOps and enterprise CI/CD pipelines control downs: **Git repositories**: Commits and pushes compiled Dataform workspaces over SSH, HTTPS, or local protocols so GitOps and enterprise CI/CD pipelines control downstream promotion.
  - Evidence: README.md#Key solution features
- **Extensions:** The extensibility framework is the structured architecture for customizing Cortex Framework's data foundation and building your own BigQuery/Dat: **Extensions:** The extensibility framework is the structured architecture for customizing Cortex Framework's data foundation and building your own BigQuery/Dataform analytical data products while keeping custom code cleanly isolated from the core cortex namespace so upstream framework updates don't overwrite or break your work.
  - Evidence: README.md#Key solution features
- **Solution content:**: **Solution content:**
  - Evidence: README.md#Key solution features
- **Data products:** Data products in Cortex Framework represent the curated, logical packaging of data assets engineered to solve specific business problems. The: **Data products:** Data products in Cortex Framework represent the curated, logical packaging of data assets engineered to solve specific business problems. They serve as the business-facing layer that powers business intelligence (BI) dashboards, reporting tools, machine learning models, and autonomous agents. Dataform pipelines transform data from the standardized data foundation layer, external zero-copy catalogs, and upstream models into available data products that can be registered directl
  - Evidence: README.md#Key solution features
- **Agentic skills and templates:** To help developers and business analysts extend the framework, Cortex Framework provides packaged skills to guide AI coding as: **Agentic skills and templates:** To help developers and business analysts extend the framework, Cortex Framework provides packaged skills to guide AI coding assistants (such as Antigravity paired with Gemini) to:
  - Evidence: README.md#Key solution features
- **Inspect schemas and lineage:** Retrieve accurate column names, types, descriptions and relationships across data and deployed data products without hallucinat: **Inspect schemas and lineage:** Retrieve accurate column names, types, descriptions and relationships across data and deployed data products without hallucination.
  - Evidence: README.md#Key solution features
- **Generate custom data products:** Automatically scaffold namespaces, manifests, table settings, SQLX/JS models, and annotations.: **Generate custom data products:** Automatically scaffold namespaces, manifests, table settings, SQLX/JS models, and annotations.
  - Evidence: README.md#Key solution features
- **Validate changes:** Run linting rules, metadata checks, and offline Dataform compilation checks before deployment.: **Validate changes:** Run linting rules, metadata checks, and offline Dataform compilation checks before deployment.
  - Evidence: README.md#Key solution features
- **Deploy conversational agents:** Provision pre-built and custom BigQuery data agent templates and publish them to Gemini.: **Deploy conversational agents:** Provision pre-built and custom BigQuery data agent templates and publish them to Gemini.
  - Evidence: README.md#Key solution features

## Technology stack

- Languages: JavaScript, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: google-auth, google-cloud-bigquery, google-cloud-bigquery-analyticshub, google-cloud-bigquery-reservation, google-cloud-datacatalog, google-cloud-dataform, google-cloud-dataplex, google-cloud-discoveryengine, google-cloud-geminidataanalytics, google-cloud-resource-manager, google-cloud-service-usage, google-cloud-storage, jinja2, pydantic, pyyaml, requests, sqlglot
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/common/__init__.py, src/common/builders/analytics_hub_catalog_builder.py, src/common/builders/assertion_resolver.py, src/common/builders/base.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cortex-framework/blob/main/README.md
- README SHA: b9c5283747f66d920e1277adad8a4f5c19a16183
- Manifests: pyproject.toml
- Sampled source files: src/common/__init__.py, src/common/builders/analytics_hub_catalog_builder.py, src/common/builders/assertion_resolver.py, src/common/builders/base.py
- Git tree state: captured
- Evidence fingerprint: f53cdcf40b5534eed1ac721d914422d5d0f74f6c721272351170e820fe71a355

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
