# GoogleCloudPlatform/bigquery-ingest-avro-dataflow-sample

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bigquery-ingest-avro-dataflow-sample
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:32:17+00:00

## Project purpose

This tutorial describes storing Avro SpecificRecord objects in BigQuery using Cloud Dataflow by automatically generating the table schema and transforming the input elements. This tutorial also showcases the usage of Avro-generated classes to materialize or transmit intermediate data between workers in your Cloud Dataflow pipeline.

## Why this project is used

Stream Avro SpecificRecord objects in BigQuery using Cloud Dataflow

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: BeamAvro, StringGenerator, avro-python3, beam-runners-google-cloud-dataflow-java, beam-sdks-java-core, beam-sdks-java-extensions-google-cloud-platform-core, beam-sdks-java-io-google-cloud-platform, commons-codec, google-cloud-pubsub, junit, log4j-core, maven-compiler-plugin, maven-shade-plugin, slf4j-api, slf4j-jdk14, wheel
- Build/package tools: Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: BeamAvro/src/main/java/com/google/cloud/solutions/beamavro/AvroToBigQuery.java, env.sh, generator/gen.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bigquery-ingest-avro-dataflow-sample/blob/master/README.md
- README SHA: 783354265acf271143cd309ee11b1f53380f4faf
- Manifests: BeamAvro/pom.xml, generator/requirements.txt
- Sampled source files: BeamAvro/src/main/java/com/google/cloud/solutions/beamavro/AvroToBigQuery.java, env.sh, generator/gen.py
- Git tree state: captured
- Evidence fingerprint: 24259dcecd4650592528c85316ff49afea86224e191e73503c12b2c3144b52ec

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
