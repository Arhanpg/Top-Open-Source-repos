# SAP Cloud SDK for AI — Java

- **Company association:** SAP
- **Upstream:** [SAP/ai-sdk-java](https://github.com/SAP/ai-sdk-java)
- **Default branch inspected:** `main`
- **Review status:** Manual README review
- **License:** Apache-2.0
- **Evidence:** [README](https://github.com/SAP/ai-sdk-java/blob/main/README.md)

## What the repository is about

SAP Cloud SDK for AI for Java is SAP's Java SDK for integrating SAP AI Core, SAP Generative AI Hub and the Orchestration Service into Java-based business applications. The README describes chat completion and related generative-AI features such as templating, grounding, data masking and content filtering.

## Why developers use it

Java enterprise applications can call the SAP AI Core and Orchestration APIs using SDK clients rather than building the HTTP integration, request models and platform-specific setup from scratch. The SDK is designed to work in SAP BTP application environments and with Java frameworks commonly used in enterprise services.

## Core features documented upstream

1. **Orchestration client:** README quick-start uses `OrchestrationClient` to invoke the Orchestration Service.
2. **Foundation-model chat completion:** example configures a model (the README example uses GPT-4o through Orchestration) and sends a prompt to produce text.
3. **Prompt configuration:** the README demonstrates `OrchestrationPrompt` and `OrchestrationModuleConfig`.
4. **Templating and content controls:** README identifies templating, content filtering and data masking.
5. **Grounding integrations:** documentation links include AI Core grounding and document-grounding guidance.
6. **Spring integration guidance:** README links Spring AI integration and shows a Spring Boot sample application.
7. **AI Core connectivity:** service-key credentials supplied as an environment variable are documented for local execution.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Main language | Java |
| Build system | Maven |
| JDK requirement | Java 17+; Java 21 LTS recommended by README |
| SAP platform dependency | SAP Cloud SDK 5.6.0+ and an SAP AI Core service instance |
| Optional integrations (not mandatory) | Spring AI 1.0+, Spring Boot 3+, CAP Java 3.0+ |
| API / model generation | README warns `...model` classes are generated from OpenAPI and marked `@Beta` |
| Sample application | Spring Boot application in `sample-code/spring-app` |

## Compatibility and stability caveats

The README says model classes in `...model` packages are generated from an OpenAPI specification and marked `@Beta`; they may change even in minor releases. A working SAP AI Core instance and an Orchestration deployment are prerequisites for the quick-start workflow. Credentials must be supplied securely; the README example uses a service key in an environment variable.

## Practical fit

The Java SDK is intended for Java business applications that need SAP-hosted foundation-model inference, prompt orchestration, grounding and related Generative AI Hub functions. It can be combined with Spring Boot, Spring AI or CAP Java, but the README lists these as optional integrations.

## Review boundary

This brief is based on the upstream README only. It does not inspect all Maven modules, execute the sample application, connect to an AI Core tenant or test the generated model APIs.

## Upstream references

- [Repository](https://github.com/SAP/ai-sdk-java)
- [README](https://github.com/SAP/ai-sdk-java/blob/main/README.md)
- [Java SDK documentation](https://sap.github.io/ai-sdk/docs/java/guides/connecting-to-ai-core)
- [Orchestration chat completion](https://sap.github.io/ai-sdk/docs/java/guides/orchestration-chat-completion)
