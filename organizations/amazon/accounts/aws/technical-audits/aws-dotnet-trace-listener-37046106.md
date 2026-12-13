# aws/aws-dotnet-trace-listener

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-dotnet-trace-listener
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:58:25+00:00

## Project purpose

The **AWS DynamoDB Trace Listener** allows System.Diagnostics.Trace calls to be written to Amazon DynamoDB.

## Why this project is used

A trace listener for System.Diagnostics that can be used to log events straight to Amazon DynamoDB.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/DynamoDBTraceListener.cs, src/Properties/AssemblyInfo.cs, SampleTraceListenerUsage/Program.cs, SampleTraceListenerUsage/Properties/AssemblyInfo.cs

## Setup and usage

- Usage Information: The trace listener can be included in your project from the [NuGet][nuget-package] package. Once included the trace listener can be configured in your application's app.config or web.config.
- Usage Information: Here is an example configuration that writes all Trace.Write calls to DynamoDB.
- Usage Information: &lt;system.diagnostics&gt;
- Usage Information: &lt;trace autoflush="true"&gt;
- Usage Information: &lt;add name="dynamo" type="Amazon.TraceListener.DynamoDBTraceListener, AWS.TraceListener"
- Usage Information: ExcludeAttributes="Callstack"
- Usage Information: HashKeyFormat="%ComputerName%-{EventType}-{ProcessId}"
- Usage Information: RangeKeyFormat="{Time}"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-dotnet-trace-listener/blob/master/README.md
- README SHA: b83f5c19a1586d610c74438e4e64acceb64323a1
- Manifests: none
- Sampled source files: src/DynamoDBTraceListener.cs, src/Properties/AssemblyInfo.cs, SampleTraceListenerUsage/Program.cs, SampleTraceListenerUsage/Properties/AssemblyInfo.cs
- Git tree state: captured
- Evidence fingerprint: aa39b763e2b86ad2f747a4060bbe164897bd4410abe9059eaa1d42831e3bef35

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
