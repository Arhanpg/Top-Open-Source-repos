# aws-samples/amazon-chime-sdk-media-streams

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-chime-sdk-media-streams
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:25:01+00:00

## Project purpose

1. A call is placed to an Amazon Chime SDK SIP media application (SMA) number 2. The SMA handler creates an Amazon Chime SDK meeting and stores the transactionId in the Dynamo DB table 3. The call is joined to the Amazon Chime SDK meeting 4. Once the meeting has been created and joined, using EventBridge notifications, a CreateMediaStreamPipelineCommand request is made to start KVS output from the Amazon Chime SDK meeting 5. The Amazon Chime SDK meeting begins streaming the attendee's audio to KVS 6. Once the KVS stream is established, an EventBridge notification triggers the EventBridge Lambda which invokes the Fargate container 7. Within the KVS Consumer 1. The KVS stream reads the MKV data from the KVS stream 2. This stream is passed through ffmpeg to convert AAC to OPUS 3. The OPUS stream is sent to Amazon Transcribe for processing 8. When a non-Partial Transcribe event is received, 

## Why this project is used

1. A call is placed to an Amazon Chime SDK SIP media application (SMA) number 2. The SMA handler creates an Amazon Chime SDK meeting and stores the transactionId in the Dynamo DB table 3. The call is joined to the Amazon Chime SDK meeting 4. Once the meeting has been created and joined, using EventBridge notifications, a CreateMediaStreamPipelineCommand request is made to start KVS output from the Amazon Chime SDK meeting 5. The Amazon Chime SDK meeting begins streaming the attendee's audio to KVS 6. Once the KVS stream is established, an EventBridge notification triggers the EventBridge Lambda which invokes the Fargate container 7. Within the KVS Consumer 1. The KVS stream reads the MKV data from the KVS stream 2. This stream is passed through ffmpeg to convert AAC to OPUS 3. The OPUS stream is sent to Amazon Transcribe for processing 8. When a non-Partial Transcribe event is received, 

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-bedrock-runtime, @aws-sdk/client-chime-sdk-media-pipelines, @aws-sdk/client-chime-sdk-meetings, @aws-sdk/client-chime-sdk-voice, @aws-sdk/client-cloudwatch, @aws-sdk/client-dynamodb, @aws-sdk/client-ecs, @aws-sdk/client-kinesis-video, @aws-sdk/client-kinesis-video-media, @aws-sdk/client-lambda, @aws-sdk/client-transcribe-streaming, @types/aws-lambda, @types/fluent-ffmpeg, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-lambda, axios, cdk-amazon-chime-resources, constructs, dotenv, esbuild, eslint, eslint-import-resolver-typescript, eslint-plugin-import, fastify, fluent-ffmpeg, fs-extra, projen, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/resources/callCountMetric/index.ts, src/resources/createCalls/index.ts, src/resources/eventBridge/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-chime-sdk-media-streams/blob/main/README.md
- README SHA: 3a90210645747984997b292337cdfeb12507f28c
- Manifests: package.json, src/resources/kvsConsumer/Dockerfile, src/resources/kvsConsumer/src/package.json
- Sampled source files: src/index.ts, src/resources/callCountMetric/index.ts, src/resources/createCalls/index.ts, src/resources/eventBridge/index.ts
- Git tree state: captured
- Evidence fingerprint: d03d62ff3402570e199daa0850161658d605e4ec8094c38d0d21dcecad9074ed

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
