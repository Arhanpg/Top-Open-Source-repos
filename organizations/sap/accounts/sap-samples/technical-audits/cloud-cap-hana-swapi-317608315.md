# SAP-samples/cloud-cap-hana-swapi

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/cloud-cap-hana-swapi
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T23:20:50+00:00

## Project purpose

SWAPI - the Star Wars API. This sample is based upon the sample at swapi.dev which in turn was based upon swapi.co. The original source can be found at https://github.com/Juriy/swapi.

## Why this project is used

SAP Cloud Application Programming Model fun sample to demonstrate many-to-many relationships.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript, CAP CDS, HTML, Vue, Go Template, Jupyter Notebook, CSS, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @cap-js-community/odata-v2-adapter, @cap-js/ai, @cap-js/cds-test, @cap-js/cds-typer, @cap-js/change-tracking, @cap-js/data-inspector, @cap-js/graphql, @cap-js/hana, @cap-js/mcp, @cap-js/notifications, @cap-js/ord, @cap-js/postgres, @cap-js/sqlite, @cap-js/telemetry, @sap-cloud-sdk/resilience, @sap/cds, @sap/cds-common-content, @sap/cds-dk, @sap/cds-fiori, @sap/dev-cap-tools, @sap/eslint-plugin-cds, @sap/hdi-deploy, @sap/xb-msg-amqp-v100, @tonejs/midi, @ui5/webcomponents, @ui5/webcomponents-fiori, @ui5/webcomponents-icons, @vitejs/plugin-vue, cds-swagger-ui-express, cors, d3, eslint, express, mermaid, p-throttle, stringify-changelog, tone, uuid, vite, vitepress, vitepress-plugin-mermaid, vitest, vue, wtf_wikipedia
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cap/app/viewer/app.js, cap/@cds-models/_/index.js, cap/@cds-models/_/index.ts, cap/@cds-models/AICore/index.js

## Setup and usage

- Download and Installation: The rest of the operations can be performed within the cap folder and there are scripts in the package.json file for major operations.
- Download and Installation: You can use npm run build to perform the cds build and should be run before deployment to HANA or whenever you make changes to the data model.
- Download and Installation: You can run npm run hana to deploy the content to your HANA database. Just be sure from the terminal that you are logged into the cf/xs cli and targeting the Account/Org/Space where you want the content to live. By default this command will create an HDI Container instance named **starwars**. **Note**: due to some strange circumstances in the lates

## Limitations and caveats

- Security & Sample Scope: This repository is a **learning and showcase sample**, not a production security baseline:
- Security & Sample Scope: * **Domain services are intentionally public:** The Star Wars OData/REST/GraphQL services (StarWarsFilm, StarWarsPeople, StarWarsPlanet, StarWarsSpecies, StarWarsStarship, StarWarsVehicle, StarWarsShow, StarWarsEpisode) use @requires: 'any' in cap/srv/services-auth.cds so learners can explore every protocol and Fiori preview out of the box without 
- Security & Sample Scope: * **DataService (/-data) requires admin by default:** Because DataService (which backs the custom /viewer browser) can read every persisted database table directly—bypassing service-layer authorization, including internal tables such as the outbox and change log—it defaults to @requires: 'admin' in cap/srv/services-auth.cds. Locally, log in as CAP'
- Security & Sample Scope: * **Opt-in open mode for local demos:** If you want zero-login access to /viewer during a local demo or workshop, activate the open-viewer profile:
- Known Issues: If you receive an error like the following when running the convertData script
- Known Issues: [Error: SQLITE_BUSY: database is locked] {
- Known Issues: query: 'DELETE FROM star_wars_People'
- Known Issues: This is caused by the parallel nature of the loading of the data in SQLite. The default script with its parallel loading works fine when you use HANA as the target persistence. However if you are using SQLite for your tempoary testing persistence, then you can use the alternative convertDataLite script instead.

## Evidence and provenance

- README: https://github.com/SAP-samples/cloud-cap-hana-swapi/blob/main/README.md
- README SHA: 56c1a0b22e8a852cf3cfaa4460a48d24c7798026
- Manifests: .devcontainer/Dockerfile, cap/package.json, site/package.json, cap/apis/package.json, scripts/scraper/package.json, cap/app/galaxy/package.json
- Sampled source files: cap/app/viewer/app.js, cap/@cds-models/_/index.js, cap/@cds-models/_/index.ts, cap/@cds-models/AICore/index.js
- Git tree state: captured
- Evidence fingerprint: 19d000e043248cefb900449517f13a2d730b6d7081e46a48ef7da7ffc61df60a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
