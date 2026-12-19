# microsoft/ApplicationInsights-statsd

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-statsd
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:26:38+00:00

## Project purpose

This SDK is NOT currently maintained or supported by Microsoft. Azure Monitor only provides support when using the supported SDKs. We’re constantly assessing opportunities to expand our support for other languages, so follow our GitHub Announcements page to receive the latest SDK news.

## Why this project is used

StatsD backend for Application Insights Node.js

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: applicationinsights, assert, gulp, gulp-istanbul, gulp-mocha, gulp-sloc, gulp-sourcemaps, gulp-tslint, gulp-typescript, run-sequence, sinon, tslint, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/appinsights.ts, gulpfile.js

## Setup and usage

- Installation and Configuration: You can add the appinsights backend into your existing StatsD project or into a new clone of the official StatsD repo.
- Usage: The backend supports counters, timers and gauges with the standard statsd format.
- Usage: In additional, custom properties can be attached to each metric using a double-underscore delimiter in this format:
- Usage: E.g. to send a counter with a custom property you could use code like this:
- Usage: const customProperties = { "title": "engineer" };
- Usage: const customPropertiesEncoded = new Buffer(JSON.stringify(customProperties)).toString("base64");
- Usage: const name = "jobs-open__" + customPropertiesEncoded;
- Usage: statsDClient.increment(name);

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-statsd/blob/master/README.md
- README SHA: 9921fe4ce9d73145c88698db89c3ff214bf5b413
- Manifests: package.json
- Sampled source files: lib/appinsights.ts, gulpfile.js
- Git tree state: captured
- Evidence fingerprint: cdb529771829e9cdadb54cc152b9a8bd0bf4a63f6e68240e3e9a2786532023df

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
