# aws-samples/aws-iot-sitewise-jmeter-java

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-iot-sitewise-jmeter-java](https://github.com/aws-samples/aws-iot-sitewise-jmeter-java)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-iot-sitewise-jmeter-java/blob/main/README.md)
- README blob SHA: 1930694ab77de98cf389688253e98db30a0f83bc
- README bytes captured: 3720
- README truncated at capture limit: False
- Repository ID: 697876453
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T19:19:05+00:00

### Short excerpt (up to 300 words)

> CLASSPATH=target/site-wise-sigv4-test-1.0-SNAPSHOT.jar CLASSPATH=$CLASSPATH:~/.m2/repository/org/apache/httpcomponents//httpclient/4.5.13/httpclient-4.5.13.jar CLASSPATH=$CLASSPATH:~/.m2/repository/org/apache/httpcomponents//httpcore/4.4.13/httpcore-4.4.13.jar CLASSPATH=$CLASSPATH:~/.m2/repository//commons-logging/commons-logging/1.2/commons-logging-1.2.jar Access to an AWS

### README headings

- Welcome to `aws-iot-sitewise-jmeter-java `
- Prerequisites
- Step 1 - AWS Credentials
- Step 2 - Download the project
- Step 3 - Try out sending messages to AWS IoT SiteWise using native Java libraries
- Build the project
- Set the classpath to include org/apache/httpcomponents/httpclient, commons-logging and the project JAR
- Inspect "SiteWiseEntries.json" under /extra and run program
- -H "Authorization: AWS4-HM...64660fc47"
- -H "x-amz-date: 202...110Z"
- -H "x-amz-security-token: IQoJ...m8A="
- sendSigV4Post result: {"errorEntries":[]}
- Step 4 - Launch JMeter and run demo TestPlan

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Set the classpath to include org/apache/httpcomponents/httpclient, commons-logging and the project JAR

> CLASSPATH=target/site-wise-sigv4-test-1.0-SNAPSHOT.jar CLASSPATH=$CLASSPATH:~/.m2/repository/org/apache/httpcomponents//httpclient/4.5.13/httpclient-4.5.13.jar CLASSPATH=$CLASSPATH:~/.m2/repository/org/apache/httpcomponents//httpcore/4.4.13/httpcore-4.4.13.jar CLASSPATH=$CLASSPATH:~/.m2/repository//commons-logging/commons-logging/1.2/commons-logging-1.2.jar

### Technology and requirements: Prerequisites

> Access to an AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 9,209 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- site-wise-sigv4-test/pom.xml (capture: captured) — dependency clues: commons-logging, httpclient, junit, maven-clean-plugin, maven-compiler-plugin, maven-deploy-plugin, maven-install-plugin, maven-jar-plugin, maven-project-info-reports-plugin, maven-resources-plugin, maven-site-plugin, maven-surefire-plugin, site-wise-sigv4-test

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-02-04T22:04:59Z
- Last pushed: 2023-10-02T13:38:35Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-iot-sitewise-jmeter-java)
- [README](https://github.com/aws-samples/aws-iot-sitewise-jmeter-java/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-iot-sitewise-jmeter-java/issues)
- [Releases](https://github.com/aws-samples/aws-iot-sitewise-jmeter-java/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
