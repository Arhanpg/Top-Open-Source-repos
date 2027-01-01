# aws-samples/amazon-gamelift-persistent-sample

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-gamelift-persistent-sample
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:37:36+00:00

## Project purpose

This sample includes how to implement persistent game server based on Amazon GameLift.

## Why this project is used

This sample includes how to implement persistent game server based on Amazon GameLift.

## Core features

- Design multiple queues and fleets for each world servers. (Scalable!): Design multiple queues and fleets for each world servers. (Scalable!)
  - Evidence: README.md#GameLift Architecture Features
- Implement poll-based patterns for matching scalable users.: Implement poll-based patterns for matching scalable users.
  - Evidence: README.md#GameLift Architecture Features

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Assets/Scripts/GameLift/GameLiftServer.cs, Assets/Scripts/GameLogic/Boss.cs, Assets/Scripts/GameLogic/Colour.cs, Assets/Scripts/GameLogic/Player.cs

## Setup and usage

- Installation: - Clone this Repository
- Installation: To start this repository, you can Run this command for this repository to clone.
- Installation: Or you are able to follow Instructions from our Workshop Material
- Installation: - Install Unity MLAPI
- Installation: Unity MLAPI is an open source framework that simplifies building networked games in Unity.
- Installation: As this library joins the Unity ecosystem, this project includes MLAPI as its Networking Library. (Official Blog)
- Installation: In order to run this sample, you need to import MLAPI source code / DLL in this repository.
- Installation: * Please Note : MLAPI is continuously updated for next generation of Unity Network Engine. The workshop will be updated continuously, but MLAPI compatibility issues may arise. If you are interested in using this sample code directly, I strongly recommand you to check the latest update of MLAPI.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-gamelift-persistent-sample/blob/main/README.md
- README SHA: 56439aa168ba855306633a0f94a2185f8a7afb41
- Manifests: none
- Sampled source files: Assets/Scripts/GameLift/GameLiftServer.cs, Assets/Scripts/GameLogic/Boss.cs, Assets/Scripts/GameLogic/Colour.cs, Assets/Scripts/GameLogic/Player.cs
- Git tree state: captured
- Evidence fingerprint: 5f8c9709eb6bff8f779bd4774cd9a0667cb6ddc9212aea9f966f2cae9a1c3338

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
