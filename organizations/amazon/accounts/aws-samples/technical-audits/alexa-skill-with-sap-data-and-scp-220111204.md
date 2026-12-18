# aws-samples/alexa-skill-with-sap-data-and-scp

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/alexa-skill-with-sap-data-and-scp
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:37:52+00:00

## Project purpose

This is a sample Alexa skill that integrates to a backend SAP application using SAP Cloud Platform and SAP Cloud Connector. This repository contains a sample SAP Cloud Platform (CloudFoundry) app that acts as an API endpoint to access backend SAP developer edition application through cloud connector. The backend SAP application and cloud connector can be in your on-premise or hosted on Amazon EC2 instances. SAP Cloud platform account can be in any region where CloudFoundry environment is supported.

## Why this project is used

This repository showcases a sample architecture for building an Alexa Skill with SAP data using SAP Cloud Platform as the integration layer.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/core, @sap/approuter, @sap/xssec, ask-sdk, aws-cdk, body-parser, express, passport, request, xml2js
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: alexa/lambda/lib/functions/aws-sap-alexa-scp-solo/index.js, alexa/lambda/lib/functions/aws-sap-alexa-scp-solo/rfcrequest.js, alexa/lambda/lib/lambda-stack.js, alexa/lambda/bin/lambda.js

## Setup and usage

No setup information established.

## Limitations and caveats

- SAP Cloud Platform setup: * Setup secure tunnel between ABAP System and SAP Cloud Platform through Cloud Connector - Set up Secure Tunnel between ABAP System and SAP Cloud Platform (CF)
- SAP Cloud Platform setup: NOTE: In the tutorial above, under Step 3: Allow access to ABAP resources, use URL path as '/' instead of '/sap/opu/odata'. This will allow SCP to access all URL paths in the backend ABAP system
- SAP Cloud Platform setup: * Configure SAP Cloud Connector for Principal propagation. Check How to Guide – Principal Propagation in an HTTPS Scenario blog for setup steps.
- SAP Cloud Platform setup: 1. In the above blog, the author uses their SCP user ID to create a dummy user certificate in cloud connector for using in CERTRULE transaction. Since you will be using your SCP, I suggest you use your email ID that was used for the SCP account to generate the dummy certificate
- SAP Cloud Platform setup: 2. In CERTRULE transaction, the author is mapping the 'User Name' to the 'Login As' attribute. Here again, use email ID for 'Login As' attribute.
- SAP Cloud Platform setup: 3. Map the email ID to an available user ID in the SAP ABAP developer edition using SU01 transaction.
- SAP Cloud Platform setup: 4. The content under 'Create Destination' is outdated in this blog. Use the steps detailed below instead
- SAP Cloud Platform setup: * Activate '/sap/bc/soap/rfc' in SICF transaction in SAP application

## Evidence and provenance

- README: https://github.com/aws-samples/alexa-skill-with-sap-data-and-scp/blob/master/README.md
- README SHA: df4c02413ca2820868b93c644ad5e58390e3846d
- Manifests: alexa/lambda/package.json, scp-odata-proxy-api/odataproxyapi/package.json, scp-odata-proxy-ui/odataproxyui/package.json, alexa/lambda/lib/functions/aws-sap-alexa-scp-solo/package.json
- Sampled source files: alexa/lambda/lib/functions/aws-sap-alexa-scp-solo/index.js, alexa/lambda/lib/functions/aws-sap-alexa-scp-solo/rfcrequest.js, alexa/lambda/lib/lambda-stack.js, alexa/lambda/bin/lambda.js
- Git tree state: captured
- Evidence fingerprint: 4b603066d6277eba4e121f188f18e46fceb310fedac41168d30029c3ac9e9b98

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
