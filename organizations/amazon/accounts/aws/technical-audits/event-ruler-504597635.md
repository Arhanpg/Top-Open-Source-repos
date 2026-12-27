# aws/event-ruler

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/event-ruler
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:56:28+00:00

## Project purpose

Event Ruler (called Ruler in rest of the doc for brevity) is a Java library that allows matching **Rules** to **Events**. An event is a list of fields, which may be given as name/value pairs or as a JSON object. A rule associates event field names with lists of possible values. There are two reasons to use Ruler:

## Why this project is used

Event Ruler is a Java library that allows matching many thousands of Events per second to any number of expressive and sophisticated rules.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: central-publishing-maven-plugin, event-ruler, exec-maven-plugin, fastdoubleparser, jackson-databind, jmh-core, jmh-generator-annprocess, jsr305, junit, maven-checkstyle-plugin, maven-compiler-plugin, maven-gpg-plugin, maven-javadoc-plugin, maven-source-plugin, spotbugs-maven-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/software/amazon/event/ruler/ACFinder.java, src/main/software/amazon/event/ruler/ACStep.java, src/main/software/amazon/event/ruler/ACTask.java, src/main/software/amazon/event/ruler/AnythingBut.java

## Setup and usage

No setup information established.

## Limitations and caveats

- The backward compatibility of using "$or" as field name in the rule: "$or" is possibly already used as a normal key in some applications (though its likely rare). For these cases,
- The backward compatibility of using "$or" as field name in the rule: Ruler tries its best to maintain the backward compatibility. Only when the 3 conditions mentioned above, will
- The backward compatibility of using "$or" as field name in the rule: ruler change behaviour because it assumes your rule really wanted an OR and was mis-configured until today. For example,
- The backward compatibility of using "$or" as field name in the rule: the rule below will keep working as normal rule with treating "$or" as normal field name in the rule and event:
- The backward compatibility of using "$or" as field name in the rule: "source": [ "aws.cloudwatch" ],
- The backward compatibility of using "$or" as field name in the rule: "metricType": [ "MetricType" ] ,
- The backward compatibility of using "$or" as field name in the rule: "namespace": [ "AWS/EC2", "AWS/ES" ]
- The backward compatibility of using "$or" as field name in the rule: Refer to /src/test/data/normalRulesWithOrWording.json for more examples that "$or" is parsed as normal field name by Ruler.

## Evidence and provenance

- README: https://github.com/aws/event-ruler/blob/main/README.md
- README SHA: 152f4f701b20aa9c3877a322913117ae0f2a26d6
- Manifests: pom.xml
- Sampled source files: src/main/software/amazon/event/ruler/ACFinder.java, src/main/software/amazon/event/ruler/ACStep.java, src/main/software/amazon/event/ruler/ACTask.java, src/main/software/amazon/event/ruler/AnythingBut.java
- Git tree state: captured
- Evidence fingerprint: 6cc0298cecf1f5a5d702b45f3ca825dd9fc2e8ae1b7f479d8944009d8e531c9b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
