# aws-samples/amazon-aggregation-query-proxy

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-aggregation-query-proxy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:09:16+00:00

## Project purpose

There are use-cases when you need to aggregate bounded result sets for a short time period from DynamoDB or Keyspaces, for example, an hourly or daily report, including all hourly or daily sales. However, Amazon DynamoDB and Keyspaces do not support the commonly seen SQL aggregation constructs such as COUNT, SUM, MIN, MAX, and GROUP BY, as aggregation queries with unbound number of partitions might take unpredictable time to execute. Because of this constraint, it is better to preprocess the operational data to do the aggregation, and storage of the processed data in Amazon DynamoDB/Keyspaces. This pattern provides a solution by placing a scalable aggregation proxy (sidecar) between your application and DynamoDB/Keyspaces.

## Why this project is used

Aggregation query proxy is a scalable sidecar application that sits between a customer application and Amazon Keyspaces/DynamoDB. It allows you to run bounded aggregation queries against Amazon Keyspaces and DynamoDB services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-aggregation-query-proxy, aws-sigv4-auth-cassandra-java-driver-plugin, bom, boto3, commons-lang3, dropwizard-auth, dropwizard-bom, dropwizard-core, dropwizard-dependencies, dropwizard-testing, duckdb_jdbc, dynamodb, jackson-databind, java-driver-core, junit-jupiter, kotlin-bom, kotlin-stdlib, locust, maven-compiler-plugin, maven-enforcer-plugin, maven-jar-plugin, maven-shade-plugin, maven-surefire-plugin, partiql-lang, query-app, unirest-java
- Build/package tools: Docker build configuration, Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: query-app/src/main/java/com/aws/aqp/api/AqpExceptionMappers.java, query-app/src/main/java/com/aws/aqp/api/PingResource.java, query-app/src/main/java/com/aws/aqp/api/QueryRequest.java, query-app/src/main/java/com/aws/aqp/api/QueryRESTController.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: As a best practice we recommend executing bounded Amazon Keyspaces (CQL) or DynamoDB (PartiQL)
- Limitations: requests against the Aggregation Query Proxy. In all cases, avoid unbounded aggregations
- Limitations: queries (without WHERE clause). Unbounded aggregation queries might lead to unpredictable execution time,
- Limitations: high JVM memory pressure on AQP nodes (OOM), or high Amazon DynamoDB/Keyspaces RCUs consumption.
- Limitations: Aggregation happens in the heap of a single AQP node, so the result set is capped. A query that
- Limitations: exceeds either cap is rejected with 413 Request Entity Too Large rather than being answered
- Limitations: | Setting | Default | Meaning |
- Limitations: | maxRows | 100000 | Maximum rows read from the data store for one query |

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-aggregation-query-proxy/blob/main/README.md
- README SHA: a116797f93f6033c895a9bbed05ba8a5b6d94cf8
- Manifests: pom.xml, build-script/Dockerfile, query-app/pom.xml, query-app/src/test/locust/ddb/requirements.txt
- Sampled source files: query-app/src/main/java/com/aws/aqp/api/AqpExceptionMappers.java, query-app/src/main/java/com/aws/aqp/api/PingResource.java, query-app/src/main/java/com/aws/aqp/api/QueryRequest.java, query-app/src/main/java/com/aws/aqp/api/QueryRESTController.java
- Git tree state: captured
- Evidence fingerprint: 66ecb921521b3ad400d135ff81c3c0600ef19ca61cd17bba08b8c16edd3adb27

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
