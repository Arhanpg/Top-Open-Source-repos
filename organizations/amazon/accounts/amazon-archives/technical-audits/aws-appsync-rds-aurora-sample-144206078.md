# amazon-archives/aws-appsync-rds-aurora-sample

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-appsync-rds-aurora-sample
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:05:38+00:00

## Project purpose

As of 11/20/2018, AWS AppSync supports Aurora Serverless as a native data source. More information is available here: Relational database data sources

## Why this project is used

An AWS AppSync Serverless resolver for the Amazon Aurora relational database.

## Core features

- GraphQL Mutations: GraphQL Mutations
  - Evidence: README.md#Features
- Create new posts: Create new posts
  - Evidence: README.md#Features
- Create comments on existing posts: Create comments on existing posts
  - Evidence: README.md#Features
- Increment view counts on existing posts: Increment view counts on existing posts
  - Evidence: README.md#Features
- Upvote comments on existing posts: Upvote comments on existing posts
  - Evidence: README.md#Features
- Downvote comments on existing posts: Downvote comments on existing posts
  - Evidence: README.md#Features
- GraphQL Queries: GraphQL Queries
  - Evidence: README.md#Features
- Get all posts by an author: Get all posts by an author
  - Evidence: README.md#Features
- Get all of the comments on a post: Get all of the comments on a post
  - Evidence: README.md#Features
- Get the number of comments on a post: Get the number of comments on a post
  - Evidence: README.md#Features
- Get all comments by an author: Get all comments by an author
  - Evidence: README.md#Features
- GraphQL Subscriptions: GraphQL Subscriptions
  - Evidence: README.md#Features
- Real time updates for comments added to a post: Real time updates for comments added to a post
  - Evidence: README.md#Features
- Real time updates for comments added by an author: Real time updates for comments added by an author
  - Evidence: README.md#Features
- Real time updates for posts added by an author: Real time updates for posts added by an author
  - Evidence: README.md#Features

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: after, assert, babel-polyfill, beautify-benchmark, benchmark, bignumber.js, buffer, core-util-is, eslint, eslint-plugin-markdown, inherits, isarray, lolex, nyc, process-nextick-args, readable-stream, safe-buffer, seedrandom, sqlstring, standard, string_decoder, tap, tape, timezone-mock, urun, utest, util-deprecate
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lamdaresolver/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-appsync-rds-aurora-sample/blob/master/README.md
- README SHA: 3dabcdcd4e20229258912374d06524931da762dc
- Manifests: src/lamdaresolver/node_modules/mysql/package.json, src/lamdaresolver/node_modules/mysql/node_modules/bignumber.js/package.json, src/lamdaresolver/node_modules/mysql/node_modules/readable-stream/package.json, src/lamdaresolver/node_modules/mysql/node_modules/safe-buffer/package.json, src/lamdaresolver/node_modules/mysql/node_modules/sqlstring/package.json, src/lamdaresolver/node_modules/mysql/node_modules/readable-stream/node_modules/core-util-is/package.json
- Sampled source files: src/lamdaresolver/index.js
- Git tree state: captured
- Evidence fingerprint: bf6e6c1664b5e913b570cd7470e5152b5d1e250142233d4d6afc4cee4fd54040

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
