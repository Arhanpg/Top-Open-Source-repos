# Gson — Java Object / JSON Conversion Library

- **Company association:** Alphabet / Google
- **Upstream:** [google/gson](https://github.com/google/gson)
- **Default branch inspected:** `main`
- **Review status:** Manual README and Maven configuration review
- **License:** Apache-2.0
- **Evidence:** [README](https://github.com/google/gson/blob/main/README.md) · [Maven parent POM](https://github.com/google/gson/blob/main/pom.xml) · [Gson module POM](https://github.com/google/gson/blob/main/gson/pom.xml)

## What the repository is about

Gson is a Java library for converting Java objects into JSON and converting JSON strings back into Java objects. The maintainers explicitly call out support for arbitrary existing Java objects, including classes whose source code is not available to the application developer.

The project is intended as a reusable serialization/deserialization library, not a standalone application or hosted JSON service.

## Why developers use it

Applications commonly need to exchange JSON with web services, persist structured data, or translate between wire formats and application objects. Gson provides a Java API for those conversions without requiring developers to add serialization annotations to every class.

## Core features documented upstream

1. **Object-to-JSON serialization:** `toJson()` converts Java object values to JSON representations.
2. **JSON-to-object deserialization:** `fromJson()` reads JSON and produces Java object values.
3. **Support for existing classes:** the README says the library can work with arbitrary objects, including pre-existing classes whose source is unavailable.
4. **Generic type support:** extensive Java Generics support is one of the project’s stated design goals.
5. **Custom representations:** callers can provide custom representations for objects.
6. **Complex object structures:** the project describes support for deep inheritance hierarchies and extensive generic types.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Primary language / runtime | Java; Gson 2.12+ documents Java 8 as the minimum runtime |
| Public API | Java library with `toJson()` and `fromJson()` |
| Build system | Maven multi-module project |
| Build command | `mvn clean verify` |
| Build JDK | README says JDK 17+ is required to build; JDK 21 is recommended |
| Runtime dependency declared in module POM | `com.google.errorprone:error_prone_annotations` |
| Test dependencies declared in module POM | JUnit, Truth, Guava / Guava testlib, Test Parameter Injector |
| Distribution | Maven Central; artifact `com.google.code.gson:gson` |

## Lifecycle and compatibility caveats

- The current README states that Gson is in **maintenance mode**: existing bugs may be fixed, but large new features are unlikely.
- Gson’s primary focus is Java. The README warns that Kotlin- or Scala-specific language features are not explicitly supported and can behave incorrectly.
- The maintainers do **not** recommend Gson for Android applications where release shrinking/obfuscation is used. Its reflective runtime can conflict with those optimizations; the README recommends considering Kotlin Serialization, which uses code generation.
- The README explicitly states that Gson is not an officially supported Google product.

These are maintainer statements and should be rechecked against the current README before a new adoption decision.

## Practical fit

Gson is a fit for Java applications that need JSON serialization/deserialization, especially when working with existing object models and generic types. For Android release apps or Kotlin-first codebases, evaluate the maintainers’ stated compatibility concerns before selecting it.

## Review boundary

This brief is based on the upstream README, root Maven POM and Gson module POM. No source-code audit, build, test run, vulnerability scan or runtime benchmark was performed.

## Upstream references

- [Repository](https://github.com/google/gson)
- [README](https://github.com/google/gson/blob/main/README.md)
- [User Guide](https://github.com/google/gson/blob/main/UserGuide.md)
- [Maven Central artifact](https://central.sonatype.com/artifact/com.google.code.gson/gson)
