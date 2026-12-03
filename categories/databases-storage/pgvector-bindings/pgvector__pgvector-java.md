---
repository: pgvector/pgvector-java
url: https://github.com/pgvector/pgvector-java
category: databases-storage
subcategory: pgvector-bindings
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pom.xml, MIT LICENSE.txt and database-library integrations inspected
---

# pgvector/pgvector-java

**GitHub:** [https://github.com/pgvector/pgvector-java](https://github.com/pgvector/pgvector-java)  
**Category:** Databases and storage / Java-family client binding for pgvector  
**Default branch:** `master`  
**Audit status:** Manual static review of the Java client, Maven metadata, supported JVM integrations and license. No JDBC connection or nearest-neighbor query was executed.

## Technology stack

- **Language support:** Java, Kotlin, Groovy and Scala.
- **Distribution:** Maven artifact `com.pgvector:pgvector`, version 0.1.6 in the inspected POM.
- **Database driver:** PostgreSQL JDBC; test integrations include Spring JDBC, Hibernate, R2DBC, Groovy SQL and Slick.
- **Build:** Maven; compiler source/target are set to Java 8 in the inspected POM.
- **License:** MIT.

## Core features

- Maps PostgreSQL's pgvector data types into JVM language objects.
- Supports JDBC, Spring JDBC, Hibernate, R2DBC, Groovy SQL and Slick usage patterns.
- Provides examples for dense/binary/sentence embeddings, hybrid and sparse search, recommendations and bulk loading.
- Supports vector insertion and nearest-neighbor SQL queries through PostgreSQL's pgvector operators.
- Documents index creation and registration of pgvector types with database connections.

## Why and how it is useful

pgvector-java is useful for Java/Kotlin/Spring applications that need to store embeddings in PostgreSQL and run vector similarity search without introducing a separate vector database. It provides type adapters and integration patterns while leaving indexing/query execution to the PostgreSQL pgvector extension.

## Evidence and verification status

- [Upstream README](https://github.com/pgvector/pgvector-java/blob/master/README.md)
- [Maven POM](https://github.com/pgvector/pgvector-java/blob/master/pom.xml)
- [LICENSE.txt](https://github.com/pgvector/pgvector-java/blob/master/LICENSE.txt)
- [pgvector PostgreSQL extension](https://github.com/pgvector/pgvector)
- Verified: supported JVM languages, Maven coordinate/version, PostgreSQL JDBC dependency, integration examples and MIT license.
- **Component boundary:** This repository is a client binding. It does not install or replace the server-side pgvector PostgreSQL extension; enable the extension in the target PostgreSQL database separately.
- **Version caveat:** README's Maven example uses version 0.1.6. Confirm the selected published artifact and PostgreSQL JDBC compatibility before pinning it.
- Not verified: JDBC serialization correctness, vector index compatibility, ORM behavior, nearest-neighbor result ordering or performance.
