# aws/aws-ops-wheel

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-ops-wheel
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:37:33+00:00

## Project purpose

The AWS Ops Wheel is a tool that simulates a random selection from a group of participants that weights away from participants recently chosen. For any group, the selection can also be rigged to suggest a particular participant that will be selected in a blatantly obvious (and sometimes hilarious) way. **Version 2.0** introduces multi-tenant architecture, advanced user management, and enterprise-grade security features.

## Why this project is used

The AWS Ops Wheel is a randomizer that biases for options that haven’t come up recently; you can also outright cheat and specify the next result to be generated.

## Core features

- **Modular CloudFormation**: Nested stacks for better organization: **Modular CloudFormation**: Nested stacks for better organization
  - Evidence: README.md#V2 Deployment Features
- **Content-Hash Layers**: Efficient Lambda layer caching and versioning: **Content-Hash Layers**: Efficient Lambda layer caching and versioning
  - Evidence: README.md#V2 Deployment Features
- **Security Validation**: Pre-deployment security checks: **Security Validation**: Pre-deployment security checks
  - Evidence: README.md#V2 Deployment Features
- **CloudFront Integration**: Global CDN deployment with cache invalidation: **CloudFront Integration**: Global CDN deployment with cache invalidation
  - Evidence: README.md#V2 Deployment Features
- **Multi-Environment**: Support for dev/staging/prod workflows: **Multi-Environment**: Support for dev/staging/prod workflows
  - Evidence: README.md#V2 Deployment Features
- **Automated Cleanup**: Old resources and layer management: **Automated Cleanup**: Old resources and layer management
  - Evidence: README.md#V2 Deployment Features

## Technology stack

- Languages: HTML, Python, JavaScript, Shell, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/core, @babel/plugin-proposal-class-properties, @babel/preset-env, @babel/preset-flow, @babel/preset-react, @babel/preset-typescript, @babel/register, ajv-keywords, amazon-cognito-identity-js, awscli, babel-loader, babel-plugin-istanbul, bootstrap, boto3, botocore, canvas, chai, chai-enzyme, cheerio, colorama, core-js, css-loader, deep-extend, enzyme, enzyme-adapter-react-16, es6-promise, extend, file-loader, flow-bin, flow-typed, font-awesome, glob-parent, history, html-loader, html-webpack-plugin, ignore-styles, isomorphic-fetch, jsdom, jsdom-global, just-extend, lodash, mini-css-extract-plugin, minimist, mocha, moment, moment-timezone, moto, nock, node-fetch, nth-check, nyc, pixi.js, pyaml, pytest, pytest-cov, pytest-html, pytest-xdist, python-dateutil, python-dotenv, randomatic, react, react-bootstrap, react-dom, react-redux, react-redux-fetch, react-router, react-router-bootstrap, react-router-dom, redux, redux-logger, redux-thunk, requests, sinon, source-map-loader, sshpk, ssri, style-loader, url, url-parse, urllib3, validate.js, webpack, webpack-cli, webpack-dev-server, y18n, yargs-parser
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ui-v2/src/auth_storage.jsx, ui-v2/src/components/app.jsx, ui-v2/src/components/confirmation_modal.jsx, ui-v2/src/components/deployment_admin_navigation.jsx

## Setup and usage

- Quick Start (Recommended V2): Deploy the enhanced multi-tenant version with advanced features:
- Quick Start (Recommended V2): **Option 1: V2 Deployment (Recommended)**
- Quick Start (Recommended V2): ./deploy-v2.sh --suffix dev --admin-email your@email.com
- Quick Start (Recommended V2): **Option 2: Legacy V1 Deployment**
- Quick Start (Recommended V2): ./deploy.sh --email your@email.com --suffix dev

## Limitations and caveats

- Deployment Admin Operations (Platform Management): ***Notes:*** Deployment Admins have cross-group platform oversight
- Deployment Admin Operations (Platform Management): - **List all wheel groups**: View every organization with statistics and activity metrics
- Deployment Admin Operations (Platform Management): - See user counts, wheel counts, creation dates, and last activity
- Deployment Admin Operations (Platform Management): - System-wide usage analytics and health monitoring
- Deployment Admin Operations (Platform Management): - **Delete wheel groups**: Permanently remove entire organizations (emergency use)
- Deployment Admin Operations (Platform Management): - Deletes ALL associated wheels, participants, users, and data
- Deployment Admin Operations (Platform Management): - Removes users from both DynamoDB and Cognito
- Deployment Admin Operations (Platform Management): - Complete cleanup with no recovery option

## Evidence and provenance

- README: https://github.com/aws/aws-ops-wheel/blob/master/README.md
- README SHA: 82d8021da9c54945647d1c2210cf9156e08ed93f
- Manifests: requirements.txt, ui-v2/package.json, ui/package.json, api-v2/integration-tests/requirements.txt
- Sampled source files: ui-v2/src/auth_storage.jsx, ui-v2/src/components/app.jsx, ui-v2/src/components/confirmation_modal.jsx, ui-v2/src/components/deployment_admin_navigation.jsx
- Git tree state: captured
- Evidence fingerprint: 9b7d7a7e0fb33c9d343486cc93f56544fcf255a3e4acf58a56f23c1f25a896eb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
