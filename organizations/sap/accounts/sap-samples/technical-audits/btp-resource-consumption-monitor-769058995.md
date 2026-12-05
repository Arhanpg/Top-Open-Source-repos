# SAP-samples/btp-resource-consumption-monitor

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/btp-resource-consumption-monitor
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:26:08+00:00

## Project purpose

Application to monitor and alert on commercial and technical consumption of BTP CPEA/BTPEA services.

## Why this project is used

Monitors the CPEA credit consumption of your global account and alerts on increased usage

## Core features

- **Billing Verification**: Provides insights in the different services active in your account, their forecasts, and distribution over the different directories, : **Billing Verification**: Provides insights in the different services active in your account, their forecasts, and distribution over the different directories, sub accounts and spaces.
  - Evidence: README.md#Capabilities
- **Cost Breakdown**: Analyzes costs based on the account structures across the different connected accounts.: **Cost Breakdown**: Analyzes costs based on the account structures across the different connected accounts.
  - Evidence: README.md#Capabilities
- **Credit Expenditure**: Displays your contract and the credit consumption, together with estimations and billing difference verification.: **Credit Expenditure**: Displays your contract and the credit consumption, together with estimations and billing difference verification.
  - Evidence: README.md#Capabilities
- **Cross Charging**: Analyzes costs based on configured tags on multiple levels.: **Cross Charging**: Analyzes costs based on configured tags on multiple levels.
  - Evidence: README.md#Capabilities
- **Monitoring & Alerting**: Configures different alerts to be triggered when costs, usage and forecasts change on a daily basis.: **Monitoring & Alerting**: Configures different alerts to be triggered when costs, usage and forecasts change on a daily basis.
  - Evidence: README.md#Capabilities
- **Cost Optimization**: Provides food for thought on how to control your spend and get the most out of your BTP investment.: **Cost Optimization**: Provides food for thought on how to control your spend and get the most out of your BTP investment.
  - Evidence: README.md#Capabilities

## Technology stack

- Languages: CAP CDS, JavaScript, TypeScript, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @cap-js-community/odata-v2-adapter, @cap-js/cds-typer, @cap-js/cds-types, @cap-js/hana, @cap-js/sqlite, @sap-cloud-sdk/connectivity, @sap-cloud-sdk/openapi, @sap-cloud-sdk/openapi-generator, @sap/cds, @sap/cds-dk, @sap/eslint-plugin-cds, @sap/hana-client, @sap/xsenv, @sap/xssec, @types/node, @types/sap__xsenv, @ui5/cli, archiver, eslint, fs-extra, glob, handlebars, jszip, mbt, properties-reader, rimraf, ts-node, typescript, ui5-task-zipper
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cf/srv/external/APIAlertNotificationService/index.ts, cf/srv/external/APIAlertNotificationService/schema/index.ts, cf/srv/external/APIJobSchedulerService/index.ts, cf/srv/external/APIJobSchedulerService/schema/index.ts

## Setup and usage

- Installation Video: Watch our installation video on YouTube:
- Installation Video: [](https://www.youtube.com/watch?v=Q0X_XF1QuAg)
- Download and Installation: This solution contains 3 installable components:
- Download and Installation: 1. A backend application (CAP Typescript) to be deployed to Cloud Foundry (CF) or Kyma
- Download and Installation: 2. *(optional)* An analytical package to be deployed to SAP Analytics Cloud (SAC)
- Download and Installation: 3. A frontend package (content package) to be deployed to SAP Work Zone (WZ)

## Limitations and caveats

- Known Issues: - **Dynamic Tile**: In case the dynamic tile of the Report application does not show your forecasted CPEA credit for this month (but shows 3 dots instead), you will need to manually create a system mapping. In the Work Zone Site Manager, navigate to the Settings menu and go to Alias Mapping. Add a new alias with the following settings: Aliases = si
- Known Issues: - **Cachebuster error 500**: In case your applications do not open from the launchpad because of a failed call to /cachebusterTokens.json, you can correct this from the Work Zone Channel Manager. Use the Update content button of the HTML5 Apps entry **2 times** (refresh the content twice consecutively), which will create the cache records in the ba
- Known Issues: - **SAC "You have no authorization to the model" or "Insufficient Privileges"**: In case the ***SAC model or story*** can not load because of an error stating "You have no authorization to the model", and opening the SAC model directly gives "Insufficient privileges", you have 2 options. Either:
- Known Issues: - update your HANA Cloud to 2024.14 (QRC 2/2024) which changes the PUBLIC profile to include the required analytical privileges (see SAP Note 2944642);
- Known Issues: - or, without updating HANA Cloud: use the HANA Cloud Cockpit to assign the missing Object Privileges to the user used to connect to the HDI. The missing privilege is the _SYS_BI::BIMC_PROPERTIES table which needs SELECT privileges.
- Known Issues: - **SAC "Can't read the view: BTPRC_MONITORING:..."**: It is possible that even after you remapped all 3 models to the correct connection, opening the ***story*** keeps on displaying this error while still showing the data at the same time. To get rid of this (un-needed) error, open your SAC story, click on edit and save. This should remove the err

## Evidence and provenance

- README: https://github.com/SAP-samples/btp-resource-consumption-monitor/blob/main/README.md
- README SHA: a72bc9c583041e582a55fd2c370486b47fb89918
- Manifests: cf/package.json, workzone/package.json, cf/app/billingdifferences/package.json, cf/app/btprcreport/package.json, cf/app/managealerts/package.json, cf/app/managetags/package.json
- Sampled source files: cf/srv/external/APIAlertNotificationService/index.ts, cf/srv/external/APIAlertNotificationService/schema/index.ts, cf/srv/external/APIJobSchedulerService/index.ts, cf/srv/external/APIJobSchedulerService/schema/index.ts
- Git tree state: captured
- Evidence fingerprint: 5f1781c48f819a638babe47da89de90d848434e496480cf5527c048d06d452c0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
