# amazon-archives/dynamodb-geo

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/dynamodb-geo
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:08:15+00:00

## Project purpose

The Geo Library for [Amazon DynamoDB][dynamodb] enables Java developers to easily create and query geospatial data. The library takes care of managing the geohash indexes required for fast and efficient execution of location-based queries over a table of items representing points of interest - latitude/longitude pairs.

## Why this project is used

The Geo Library for [Amazon DynamoDB][dynamodb] enables Java developers to easily create and query geospatial data. The library takes care of managing the geohash indexes required for fast and efficient execution of location-based queries over a table of items representing points of interest - latitude/longitude pairs.

## Core features

- **Box Queries:** Return all of the items that fall within a pair of geo points that define a rectangle as projected onto a sphere.: **Box Queries:** Return all of the items that fall within a pair of geo points that define a rectangle as projected onto a sphere.
  - Evidence: README.md#Features
- **Radius Queries:** Return all of the items that are within a given radius of a geo point.: **Radius Queries:** Return all of the items that are within a given radius of a geo point.
  - Evidence: README.md#Features
- **Basic CRUD Operations:** Create, retrieve, update, and delete geospatial data items.: **Basic CRUD Operations:** Create, retrieve, update, and delete geospatial data items.
  - Evidence: README.md#Features
- **Easy Integration:** Adds functionality to the AWS SDK for Java in your server application.: **Easy Integration:** Adds functionality to the AWS SDK for Java in your server application.
  - Evidence: README.md#Features
- **Customizable:** Access to raw request and result objects from the AWS SDK for Java.: **Customizable:** Access to raw request and result objects from the AWS SDK for Java.
  - Evidence: README.md#Features

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk, dynamodb-geo, dynamodb-geo-server, guava-r09, javax.servlet-api, junit, maven-compiler-plugin, maven-gpg-plugin, maven-war-plugin, s2-geometry-java
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/dynamodb-geo-server/src/main/java/com/amazonaws/geo/server/GeoDynamoDBServlet.java, samples/dynamodb-geo-server/src/main/java/com/amazonaws/geo/server/util/Utilities.java, src/com/amazonaws/geo/dynamodb/internal/DynamoDBManager.java, src/com/amazonaws/geo/dynamodb/internal/DynamoDBUtil.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/dynamodb-geo/blob/master/README.md
- README SHA: 582b6737a54824a269a6cfd82ad603239d970cfb
- Manifests: pom.xml, samples/dynamodb-geo-server/pom.xml
- Sampled source files: samples/dynamodb-geo-server/src/main/java/com/amazonaws/geo/server/GeoDynamoDBServlet.java, samples/dynamodb-geo-server/src/main/java/com/amazonaws/geo/server/util/Utilities.java, src/com/amazonaws/geo/dynamodb/internal/DynamoDBManager.java, src/com/amazonaws/geo/dynamodb/internal/DynamoDBUtil.java
- Git tree state: captured
- Evidence fingerprint: 73e8fda86a233d3afaa6ec941b04c375aa65e44208183508c7070599444afec7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
