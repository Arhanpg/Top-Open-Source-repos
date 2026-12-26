# aws-samples/amazon-connect-twitter-listener

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-twitter-listener
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:40:59+00:00

## Project purpose

This project contains source code and supporting files for twitter streaming to Amazon Connect Tasks. Tweets are filtered on the specified tag and analyzed using comprehend to identify language and sentiment. Both tags are added as attributes to the task so additional branching decisions can be made.

## Why this project is used

This project contains source code and supporting files for twitter streaming to Amazon Connect Tasks. Tweets are filtered on the specified tag and analyzed using comprehend to identify language and sentiment. Both tags are added as attributes to the task so additional branching decisions can be made.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: tweepy
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ListenerScript/twitter-stream.py, Stream-Processor/lambda_function.py, Twitter-Replier/lambda_function.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-twitter-listener/blob/main/README.md
- README SHA: 4f1ec904dd8ee10c5874e323114367c50e1050ca
- Manifests: Stream-Processor/requirements.txt, twitter-layer/requirements.txt, Twitter-Replier/requirements.txt
- Sampled source files: ListenerScript/twitter-stream.py, Stream-Processor/lambda_function.py, Twitter-Replier/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: bb1914f99f080876682e0bd8539b5b0c5d519cdf52aed2ae51fdd1188f6b6385

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
