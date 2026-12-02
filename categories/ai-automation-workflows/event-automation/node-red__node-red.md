---
repository: node-red/node-red
url: https://github.com/node-red/node-red
category: ai-automation-workflows
subcategory: event-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, package layout and Apache-2.0 LICENSE inspected
---

# node-red/node-red

**GitHub:** [https://github.com/node-red/node-red](https://github.com/node-red/node-red)  
**Category:** AI automation and workflow systems / event-driven low-code automation  
**Default branch:** `main`  
**Audit status:** Manual static review of the editor/runtime architecture, root package metadata and license. No Node-RED runtime or flow was launched.

## Technology stack

- **Runtime:** Node.js; root package `node-red` version 5.0.10 in the inspected manifest.
- **Application architecture:** Node-RED runtime, editor client, editor API, registry and built-in node packages in a JavaScript monorepo.
- **Flow model:** JSON flow definitions connecting input, transformation and output nodes.
- **Extensibility:** npm-installable community nodes and reusable shared flows from the Node-RED Library.
- **Build/test tooling:** npm, Mocha, ESLint, JSDoc and coverage tooling.
- **License:** Apache-2.0.

## Core features

- Browser-based low-code visual programming environment for event-driven applications.
- Connects hardware, APIs, protocols, messaging systems and online services using a flow graph.
- Nodes represent triggers, functions, transformations and output actions; users wire them together visually.
- Supports JavaScript-based custom logic and a large ecosystem of community nodes.
- Flows can be exported, shared, versioned and run on a local server or deployed environment.
- Quick-start instructions install the Node.js package globally and start the editor at the local Node-RED web interface.

## Why and how it is useful

Node-RED is useful for event-driven integration and automation, especially for IoT, home/industrial automation, API glue, message routing and lightweight service orchestration. Its visual flow editor makes it approachable for users who want to connect components without creating a complete application, while custom nodes and JavaScript offer an escape hatch for advanced logic.

## Evidence and verification status

- [Upstream README](https://github.com/node-red/node-red/blob/main/README.md)
- [Root package.json](https://github.com/node-red/node-red/blob/main/package.json)
- [LICENSE](https://github.com/node-red/node-red/blob/main/LICENSE)
- [Node-RED documentation](https://nodered.org/docs/)
- Verified: package version, runtime entry point, build/test commands, flow/node architecture, ecosystem links and Apache-2.0 license.
- **Security caveat:** A flow can invoke arbitrary node functionality, access network endpoints and process credentials. Treat imported flows and third-party nodes as code; isolate deployments and restrict editor access.
- **Deployment caveat:** A local editor start is a development/quick-start path. Production deployments need authentication, TLS/reverse proxy, persistent storage, runtime updates and carefully managed node dependencies.
- Not verified: flow execution, community-node quality, supported hardware matrix, performance, or production security.
