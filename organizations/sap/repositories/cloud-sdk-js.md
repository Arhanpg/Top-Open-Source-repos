# SAP Cloud SDK for JavaScript — SAP BTP Application Integration

- **Company association:** SAP
- **Upstream:** [SAP/cloud-sdk-js](https://github.com/SAP/cloud-sdk-js)
- **Default branch inspected:** `main`
- **Review status:** Manual README and package manifest review
- **License:** Apache-2.0
- **Evidence:** [README](https://github.com/SAP/cloud-sdk-js/blob/main/README.md) · [package.json](https://github.com/SAP/cloud-sdk-js/blob/main/package.json)

## What the repository is about

SAP Cloud SDK for JavaScript is a set of libraries for building side-by-side extension applications on SAP Business Technology Platform and integrating them with SAP solutions such as SAP S/4HANA and SAP SuccessFactors.

The repository publishes multiple packages for HTTP requests, connectivity, OData access, API generation and test utilities.

## Why developers use it

Developers building extensions around SAP applications need to connect securely to SAP services and work with SAP APIs. The SDK packages common connectivity, HTTP and OData patterns so an application can focus on its business logic rather than repeatedly implementing platform integration.

## Core features and packages documented upstream

1. **HTTP client:** generic HTTP-client functionality with built-in SAP-specific connectivity support and `executeHttpRequest()`.
2. **Connectivity package:** dedicated package for SAP connectivity-related functions.
3. **OData clients:** packages for OData v2 and OData v4.
4. **API / client generation:** generator and OpenAPI-related packages are included in the monorepo.
5. **Test utilities:** test utility packages and integration/type/e2e test packages appear in the workspace scripts.
6. **Monorepo build orchestration:** Turborepo scripts coordinate compilation, tests, documentation and package generation.
7. **Migration guidance:** README announces version 4 and provides an upgrade guide.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Languages | JavaScript / TypeScript ecosystem |
| Package manager | pnpm |
| Monorepo build | Turborepo |
| Type checking / API tooling | TypeScript, TypeDoc and API tooling scripts |
| Testing | Jest, type tests, integration tests and end-to-end test packages |
| Code quality | ESLint and dependency/circular import checks |
| Published package families | `@sap-cloud-sdk/http-client`, connectivity, OData v2/v4, generator and test utilities |
| Platform integration | SAP Business Technology Platform and SAP application APIs |

## Version and lifecycle considerations

The README states that version 4 has been released on npm and recommends upgrading. It says version 3.x will not be actively maintained, except for critical security vulnerabilities for up to three months. Migration work should follow the current version-4 upgrade guide.

## Practical fit

This SDK is relevant to JavaScript/TypeScript services that extend SAP applications or integrate with SAP BTP, SAP S/4HANA and SuccessFactors. It is not a general-purpose HTTP client; its value is the SAP-specific connectivity and API integration.

## Review boundary

This brief is based on the upstream README and root package manifest. Individual package implementations and API compatibility for each SAP service were not exhaustively reviewed, and no build or integration test was run.

## Upstream references

- [Repository](https://github.com/SAP/cloud-sdk-js)
- [README](https://github.com/SAP/cloud-sdk-js/blob/main/README.md)
- [Root package.json](https://github.com/SAP/cloud-sdk-js/blob/main/package.json)
- [Documentation](https://sap.github.io/cloud-sdk/docs/js/overview)
