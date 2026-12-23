# aws-samples/amazon-cloudfront-s3-hls-invalidator

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudfront-s3-hls-invalidator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:21:16+00:00

## Project purpose

When an encoder fails to upload an update to the media playlist, its often times preferable to have this object return a 404 when it is considered stale. A stale playlist contains only segments that are behind the live edge and thus may require a playback switch to a different quality tier or media path altogether. By returning a 404, the client playback device is able to make a switching decision in an attempt to continue playback rather than getting stuck on the stale playlist.

## Why this project is used

When an encoder fails to upload an update to the media playlist, its often times preferable to have this object return a 404 when it is considered stale. A stale playlist contains only segments that are behind the live edge and thus may require a playback switch to a different quality tier or media path altogether. By returning a 404, the client playback device is able to make a switching decision in an attempt to continue playback rather than getting stuck on the stale playlist.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, iso8601, m3u8, pytest, requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: detect_stale_m3u8/app.py, detect_stale_m3u8/__init__.py, m3u8Parse/python/iso8601/__init__.py, m3u8Parse/python/iso8601/iso8601.py

## Setup and usage

- This project is intended for education purposes only and not for production usage.: A redundant Live streaming architecture with AWS Elemental MediaLive standard channel, provides two pipelines of media processing and two identical outputs. In this example, each output is HLS format to a separate S3 bucket, using the Redundant HLS manifests (https://docs.aws.amazon.com/medialive/latest/ug/hls-redundant-manifests.html) feature. Alt
- This project is intended for education purposes only and not for production usage.: For either modes, any failure to update manifest and segments will result in the live stream going “stale” whereby Players will receive 200 HTTP code responses from the origin, but typically play the last few segments of Video/Audio and then stop. This code will detect stale variant playlists to force 404 HTTP error codes to the downstream Amazon C
- This project is intended for education purposes only and not for production usage.: This SAM application deploys the following services:
- This project is intended for education purposes only and not for production usage.: 1. Amazon S3 bucket - for Live encoder to post media and manifests
- This project is intended for education purposes only and not for production usage.: 1. AWS Lambda - to run python code that checks for stale HLS playlists
- This project is intended for education purposes only and not for production usage.: 1. Amazon CloudFront - distribution to stream to 3rd party HLS players

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudfront-s3-hls-invalidator/blob/main/README.md
- README SHA: 4692a38c290572a3f1f7ab234f0a5e58d8bee2f5
- Manifests: detect_stale_m3u8/requirements.txt, m3u8Parse/requirements.txt, tests/requirements.txt
- Sampled source files: detect_stale_m3u8/app.py, m3u8Parse/python/iso8601/__init__.py, m3u8Parse/python/iso8601/iso8601.py
- Git tree state: captured
- Evidence fingerprint: a91ec69f4f4c42ef953467e2a6caf6ab3cc9fae9a733b90d652cabad2c22ce31

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
