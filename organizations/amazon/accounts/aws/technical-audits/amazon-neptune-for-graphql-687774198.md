# aws/amazon-neptune-for-graphql

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-neptune-for-graphql
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:55:22+00:00

## Project purpose

The Amazon Neptune utility for GraphQL&trade; is a Node.js command-line utility to help with the creation and maintenance of a GraphQL API for the Amazon Neptune Database or Neptune Analytics graph. It is a no-code solution for a GraphQL resolver when GraphQL queries have a variable number of input parameters and return a variable number of nested fields.

## Why this project is used

Amazon Neptune utility for GraphQL™ schemas and resolvers

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @apollo/server, @apollo/subgraph, @aws-sdk/client-appsync, @aws-sdk/client-iam, @aws-sdk/client-lambda, @aws-sdk/client-neptune, @aws-sdk/client-neptune-graph, @aws-sdk/client-neptunedata, @aws-sdk/credential-providers, @eslint/js, @jest/test-sequencer, adm-zip, archiver, aws4-axios, axios, dotenv, eslint, globals, graphql, graphql-tag, jest, ora, pino, pino-pretty, prettier, retry-axios, semver
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/CDKPipelineApp.js, src/changes.js, src/graphdb.js, src/help.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Known limitations: - @graphQuery using Gremlin works only if the query returns a scalar value, one
- Known limitations: elementMap(), or list as elementMap().fold(), this feature is under
- Known limitations: - Neptune RDF database and SPARQL language is not supported.
- Known limitations: - Querying Neptune via SDK is not yet supported for Apollo Server, only HTTPS is
- Known limitations: - Schemas specified by --input-schema-file with --create-update-aws-pipeline
- Known limitations: may not contain custom scalars.
- Known limitations: See AWS App Sync Scalar types in GraphQL
- Known limitations: for more information.

## Evidence and provenance

- README: https://github.com/aws/amazon-neptune-for-graphql/blob/main/README.md
- README SHA: 137742e6a6e30e78272ddf150e084ffd89f1bf9a
- Manifests: package.json, test/package.json, templates/ApolloServer/package.json, templates/Lambda4AppSyncGraphSDK/package.json, templates/Lambda4AppSyncHTTP/package.json, templates/Lambda4AppSyncSDK/package.json
- Sampled source files: src/CDKPipelineApp.js, src/changes.js, src/graphdb.js, src/help.js
- Git tree state: captured
- Evidence fingerprint: 5e03b54f27504c9e82206c03eb08538d6f430a202786b7ca491b406300a17fbc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
