# google/cad_campaign_anomaly_detector

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cad_campaign_anomaly_detector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:27:40+00:00

## Project purpose

A simple ad script solution that monitors accounts and campaigns for anomalies in various metrics. An anomaly is a significant increase/decrease between past and current time lengths. CAD can be scheduled to run recurringly and automatically. It will send the users emails when anomalies are caught.

## Why this project is used

A simple ad script solution that monitors accounts and campaigns for anomalies in various metrics. An anomaly is a significant increase/decrease between past and current time lengths. CAD can be scheduled to run recurringly and automatically. It will send the users emails when anomalies are caught.

## Core features

- Simplified and more interactive UI: Simplified and more interactive UI
  - Evidence: README.md#Features
- Three new built-in time-length comparisons:: Three new built-in time-length comparisons:
  - Evidence: README.md#Features
- Within Today: comparing last-hour (with data) vs. hourly average of all the hours today before it.: Within Today: comparing last-hour (with data) vs. hourly average of all the hours today before it.
  - Evidence: README.md#Features
- Today vs. Yesterday: Since today data is not finished, the comparison would be midnight till last data hour for both days.: Today vs. Yesterday: Since today data is not finished, the comparison would be midnight till last data hour for both days.
  - Evidence: README.md#Features
- Today vs. daily average of past instances of same weekday as today: Since today data is not finished, the comparison would be midnight till last data hour for e: Today vs. daily average of past instances of same weekday as today: Since today data is not finished, the comparison would be midnight till last data hour for every past same weekday.
  - Evidence: README.md#Features
- Tip: You can click on "logs" tab in G-Ads script UI. Search for the text current query and past query to see what queries were sent to the Google Ads API. In th: Tip: You can click on "logs" tab in G-Ads script UI. Search for the text current query and past query to see what queries were sent to the Google Ads API. In the same way you can see current results and past results for the raw responses from Google Ads API.
  - Evidence: README.md#Features
- Allows comparing custom past and current time lengths.: Allows comparing custom past and current time lengths.
  - Evidence: README.md#Features
- Monitor account level and/or campaign level.: Monitor account level and/or campaign level.
  - Evidence: README.md#Features
- Can filter out metrics with too low (insignificant) absolute numbers.: Can filter out metrics with too low (insignificant) absolute numbers.
  - Evidence: README.md#Features
- Various metrics.: Various metrics.
  - Evidence: README.md#Features
- Define upper and lower change threshold as anomalies.: Define upper and lower change threshold as anomalies.
  - Evidence: README.md#Features

## Technology stack

- Languages: JavaScript, GLSL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/cad_campaign_anomaly_detector/blob/main/README.md
- README SHA: 0bafa6cbec25b8bef216ab1333c2ede9fc2443b3
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 2e214c9bb432d4686bbd5a0c25c2f56d7bb2bf0902894c4029b5a10b478aca21

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
