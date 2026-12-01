# Siemens — repository catalogue

Company account: [Siemens](https://github.com/Siemens)

**Inventory status:** not yet exhaustive. The list below contains only projects whose README has been reviewed and documented in this catalogue. It is not a complete organization listing.

| Repository | Purpose | Audit |
|---|---|---|
| [MindConnect NodeJS — Insights Hub / Industrial IoT SDK](mindconnect-nodejs.md) ([upstream](https://github.com/mindsphere/mindconnect-nodejs)) | A Node.js/TypeScript library, SDK, command-line interface and development proxy for connecting Industrial IoT agents and applications to Siemens Insights Hub (formerly MindSphere). It supports agent onboarding, asset data modelling, data mapping and telemetry upload. | README reviewed |
| [Industrial Edge — Hands-on App Developer Guide](industrial-edge-hands-on-app.md) ([upstream](https://github.com/industrial-edge/Developer-Guide-Hands-on-App)) | A tutorial/sample application showing how to develop an Industrial Edge app that collects, processes, stores and visualizes data from an OPC UA server connected to a PLC. It demonstrates how system apps, MQTT messaging and a custom analytics container can be combined on an Industrial Edge Device. | README reviewed |

## Completeness

Do not treat this file as exhaustive until the full public repository listing for the verified company account has been retrieved with pagination and reconciled against these README-audited records.


## Official Siemens project-account discovery — 24 November 2026

No manually interpreted project dossiers have yet been added to this index. Siemens's official Open Source portal explicitly identifies these two product-specific GitHub organizations:

| GitHub account | Example public repository |
|---|---|
| [mindsphere](https://github.com/mindsphere) | [mindsphere/mindconnect-nodejs](https://github.com/mindsphere/mindconnect-nodejs) |
| [industrial-edge](https://github.com/industrial-edge) | [industrial-edge/Developer-Guide-Hands-on-App](https://github.com/industrial-edge/Developer-Guide-Hands-on-App) |

The source describes them as product-specific project accounts; it does not establish blanket ownership or authorship of all account repositories.


## README-reviewed repositories — 24 November 2026

Two additional detailed project briefs have been added from direct README inspection: MindConnect NodeJS and the Industrial Edge hands-on app guide. The first is an IoT connectivity SDK; the second is a tutorial/sample for OPC UA, MQTT, Python analytics and time-series storage.

## Manually reviewed Industrial Edge project briefs — 1 December 2026

| Repository brief | Upstream | Purpose and verified stack | Review |
|---|---|---|---|
| [Industrial Edge AI SDK](industrial-edge-ai-sdk.md) | [industrial-edge/ai-sdk](https://github.com/industrial-edge/ai-sdk) | Python SDK and notebook templates for authoring, packaging and testing AI Inference Server pipelines. | Manual README review |
| [Connectivity Tester](connectivity-tester.md) | [industrial-edge/connectivity-tester](https://github.com/industrial-edge/connectivity-tester) | Edge network diagnostics; Python/Flask backend, JavaScript/React UI, Docker, Ping/DNS/NTP/OPC UA/HTTP. | Manual README review |
| [Archiving & Visualization Demo](archiving-and-visualization.md) | [industrial-edge/archiving-and-visualization](https://github.com/industrial-edge/archiving-and-visualization) | PLC-to-time-series demo; OPC UA, MQTT Databus, MQTT collector, InfluxDB 2.6.1, Docker Compose. | Manual README/Compose review |

These projects are published in the separate Industrial Edge account linked as a Siemens product-specific project account; they are not repositories under the primary `Siemens` login.
