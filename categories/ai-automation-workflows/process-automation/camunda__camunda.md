---
repository: camunda/camunda
url: https://github.com/camunda/camunda
category: ai-automation-workflows
subcategory: process-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gradle project setup, NOTICE and both repository license documents inspected
---

# camunda/camunda

**GitHub:** [https://github.com/camunda/camunda](https://github.com/camunda/camunda)  
**Category:** AI automation and workflow systems / enterprise process orchestration  
**Default branch:** `main`  
**Audit status:** Manual static review of the Camunda 8 component architecture, Gradle project setup, repository notice and license files. No Camunda cluster, worker or process instance was deployed.

## Technology stack

- **Primary language/build:** Java with Kotlin-based Gradle configuration; the inspected root Gradle build configures Java 25 toolchains.
- **Process engine:** Zeebe, the cloud-native process engine for Camunda 8.
- **Orchestration components:** Tasklist, Operate, Identity and Optimize.
- **Modeling / integration components:** Web Modeler, Desktop Modeler, BPMN/DMN, Forms and Connectors are documented as part of the wider Camunda 8 stack.
- **Infrastructure:** Docker and Kubernetes deployment; Kafka and other message queues can trigger workflows.
- **Architecture:** Multi-module Gradle monorepo including Zeebe, gateways, clients, identity, operate, optimize, queue/storage and web applications.

## Core features

- Models business processes visually using BPMN 2.0 and decisions using DMN.
- Combines deterministic business-process steps with dynamic steps handled by AI agents.
- Can orchestrate agents built with different frameworks alongside people and external services.
- Provides human task handling, process operations, identity/access management and process analytics.
- Supports horizontally scaled workers and fault-tolerant workflow execution.
- Provides client APIs and connectors for integrating external applications and message systems.

## Why and how it is useful

Camunda is useful for long-running, auditable business processes that must coordinate software systems, human approvals and AI agents under explicit process control. BPMN/DMN can define the deterministic parts of the process, while agent steps handle less structured decisions. It is an enterprise process-orchestration platform rather than a simple personal task automation tool.

## Evidence and verification status

- [Upstream README](https://github.com/camunda/camunda/blob/main/README.md)
- [Gradle build configuration](https://github.com/camunda/camunda/blob/main/build.gradle.kts)
- [NOTICE](https://github.com/camunda/camunda/blob/main/NOTICE.txt)
- [Apache 2.0 license text](https://github.com/camunda/camunda/blob/main/licenses/APACHE-2.0.txt)
- [Camunda License 1.0](https://github.com/camunda/camunda/blob/main/licenses/CAMUNDA-LICENSE-1.0.txt)
- Verified: current product/component descriptions, BPMN/DMN and agentic-orchestration positioning, Java 25 build configuration and both license texts in the repository.
- **Critical license caveat:** The repository does not have a single root LICENSE file. It includes Apache-2.0 and a separate Camunda License 1.0. The Camunda License grants use limited to non-production environments (development, staging, testing, QA, demonstration or evaluation); production use requires a commercial license. Do not assume Apache-2.0 applies to the entire repository or all components.
- **Deployment caveat:** Production use involves a multi-component cluster, identity/security configuration, storage/queue sizing, monitoring and lifecycle management.
- Not verified: which individual modules are governed by which license beyond the included repository-level license evidence, cluster deployment, BPMN execution semantics, throughput, availability or production readiness.
