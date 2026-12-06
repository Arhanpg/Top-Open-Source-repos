# cdklabs/cdk-tweet-queue

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-tweet-queue
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T01:58:09+00:00

## Project purpose

This is an AWS CDK construct library which allows you to get a feed of Twitter search results into an SQS queue. It works by periodically polling the freely available [Twitter Standard Search API](https://developer.twitter.com/en/docs/tweets/search/api-reference/get-search-tweets.html) and sending all new tweets to an SQS queue.

## Why this project is used

SQS queue fed with a stream of tweets from a Twitter search

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/integ-runner, @aws-cdk/integ-tests-alpha, @stylistic/eslint-plugin, @types/jest, @types/node, @types/twitter, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-sdk, cdklabs-projen-project-types, commit-and-tag-version, constructs, esbuild, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, projen, ts-node, twitter, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/index.ts, lib/poller/index.ts, lib/__tests__/integ-test.ts, lib/__tests__/tweet-queue.test.ts

## Setup and usage

- Usage: Use npm to install the module in your CDK project. This will also add it to
- Usage: your package.json file.
- Usage: $ npm install cdk-tweet-queue
- Usage: Add a TweetQueue to your CDK stack:
- Usage: import { TweetQueue } from 'cdk-tweet-queue';
- Usage: const queue = new TweetQueue(this, 'TweetStream', {
- Usage: // this is the ARN of the secret you stored
- Usage: secretArn: 'arn:aws:secretsmanager:us-east-1:1234567891234:secret:xxxxxxxxx',

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-tweet-queue/blob/main/README.md
- README SHA: b3bf67451917b97777d29621d9a8166b4f005fbe
- Manifests: package.json
- Sampled source files: lib/index.ts, lib/poller/index.ts, lib/__tests__/integ-test.ts, lib/__tests__/tweet-queue.test.ts
- Git tree state: captured
- Evidence fingerprint: b9cd7a27ce56a4ea0d30432af9f40fa3ea69979ca2e62b4cc7823a96b4dab991

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
