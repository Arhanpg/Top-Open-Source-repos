# Application Insights JavaScript SDK — Browser Telemetry

- **Company association:** Microsoft
- **Upstream:** [microsoft/ApplicationInsights-JS](https://github.com/microsoft/ApplicationInsights-JS)
- **Default branch inspected:** `main`
- **Review status:** Manual README and package manifest review
- **License:** MIT
- **Evidence:** [README](https://github.com/microsoft/ApplicationInsights-JS/blob/main/README.md) · [package.json](https://github.com/microsoft/ApplicationInsights-JS/blob/main/package.json)

## What the repository is about

The Application Insights JavaScript SDK instruments browser applications so telemetry can be sent to Azure Application Insights. The README explicitly says this SDK targets browser environments; it is not intended for Node.js applications.

The repository provides the web SDK package, build tooling, tests, examples and extension integration points.

## Why web developers use it

Browser applications need visibility into client-side behavior, page performance and errors. Application Insights provides an instrumentation library that allows web applications to collect telemetry for monitoring and diagnostics in Azure.

## Core features and capabilities documented upstream

1. **Browser application instrumentation:** SDK intended for browser environments.
2. **Dynamic configuration (v3):** README says the current v3 line supports dynamic configuration changes after initialization.
3. **Extension model:** the README describes extensions and, for v2, add/remove and unloading behavior.
4. **Single-page application support:** the README has dedicated sections for SPA instrumentation.
5. **OpenTelemetry tracing API:** the README documents an OpenTelemetry tracing API integration.
6. **Source map support and performance tooling:** dedicated sections cover source maps, performance and SDK module formats.
7. **CDN and npm distribution:** README documents browser script distribution and npm package usage.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Target environment | Web browsers; README says use a separate Node.js SDK for Node apps |
| Package | `@microsoft/applicationinsights-web` |
| Language / build tooling | JavaScript and TypeScript toolchain |
| Runtime requirement in package manifest | Node engine range for repository tooling/package operations: `>=22.23.4 <23 || >=24.22.1 <25 || >=26.12.1 <27` |
| Build orchestration | Microsoft Rush |
| Bundling / tooling | Rollup, Grunt, TypeScript, Puppeteer, ESLint and related plugins |
| Package version inspected | `3.4.6` in the inspected package.json |

The package's Node engine declaration is taken from the repository package manifest. The README's target is the browser; do not confuse the Node engine declaration used by the repo's package/build tooling with the runtime target of the telemetry SDK in deployed web pages.

## Version and operational caveats

- The README identifies v3 as the supported current line; v2 is feature-frozen and receives critical bug fixes only, while v1 is no longer actively maintained.
- The README includes an urgent notice to stop using the legacy `az416426.vo.msecnd.net` CDN host and migrate scripts to `https://js.monitor.azure.com/scripts/...`.
- The README says ES3 support was removed in v3; the stated minimum browser JavaScript runtime target is ES5 (IE9+).
- For server-side Node applications, the README directs developers to the separate ApplicationInsights-node.js repository.

## Practical fit

Use this SDK to instrument browser-based single-page or traditional web applications that send telemetry to Azure Application Insights. Choose the separate Node.js SDK for server-side Node instrumentation.

## Review boundary

This brief is based on the upstream README and package.json. It does not execute telemetry collection, inspect every extension package, evaluate data collection settings or validate tenant-specific configuration.

## Upstream references

- [Repository](https://github.com/microsoft/ApplicationInsights-JS)
- [README](https://github.com/microsoft/ApplicationInsights-JS/blob/main/README.md)
- [Package manifest](https://github.com/microsoft/ApplicationInsights-JS/blob/main/package.json)
- [Application Insights documentation](https://learn.microsoft.com/azure/azure-monitor/app/javascript)
