# awslabs/aws-amplify-identity-broker

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-amplify-identity-broker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:11:59+00:00

## Project purpose

__DISCLAIMER:__ _This project is a code sample provided as an illustration of how to achieve and identity broker and SSO on top of Amazon Cognito. Doing this provides extra flexibility at the price of more responsibility on customer side (see section "Comparison with the Amazon Cognito Hosted UI" for a visual comparison of the responsibility shift). Most customers should use the Amazon Cognito hosted UI as a production ready solution. If you decide to use this project in production make sure you have engineering resources to maintain it as well as expertise to keep it secure._

## Why this project is used

A centralized login and SSO application to authenticate several websites and mobile apps.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/ui-react, @material-ui/core, @material-ui/icons, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, amazon-cognito-identity-js, aws-amplify, axios, cypress, jwt-decode, mocha, mochawesome, nth-check, qrcode.react, react, react-app-rewired, react-dom, react-redux, react-responsive, react-router-dom, react-scripts, redux, start-server-and-test, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: amplify/backend/function/amplifyIdentityBrokerAccountConfirmation/src/index.js, amplify/backend/function/amplifyIdentityBrokerAuthorize/src/index.js, amplify/backend/function/amplifyIdentityBrokerClients/src/index.js, amplify/backend/function/amplifyIdentityBrokerCreateAuthChallenge/src/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See Security Issue Notifications for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-amplify-identity-broker/blob/master/README.md
- README SHA: 8879b12482ff290fb25c9c3b35ec3b659b076dda
- Manifests: package.json, amplify/backend/function/amplifyIdentityBrokerAccountConfirmation/src/package.json, amplify/backend/function/amplifyIdentityBrokerAuthorize/src/package.json, amplify/backend/function/amplifyIdentityBrokerClients/src/package.json, amplify/backend/function/amplifyIdentityBrokerCreateAuthChallenge/src/package.json, amplify/backend/function/amplifyIdentityBrokerCustomMessage/src/package.json
- Sampled source files: amplify/backend/function/amplifyIdentityBrokerAccountConfirmation/src/index.js, amplify/backend/function/amplifyIdentityBrokerAuthorize/src/index.js, amplify/backend/function/amplifyIdentityBrokerClients/src/index.js, amplify/backend/function/amplifyIdentityBrokerCreateAuthChallenge/src/index.js
- Git tree state: captured
- Evidence fingerprint: 0e81bde6b8952de0332a91cdfe2814b3ab54d32ba88b0449c76279f20cd1ed33

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
