# baidu/Jprotobuf-rpc-socket

- Company: Baidu
- GitHub account: [baidu](https://github.com/baidu)
- Repository: https://github.com/baidu/Jprotobuf-rpc-socket
- Default branch inspected: master
- Repository ID: 26525663
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package metadata and selected implementation files inspected; no build, tests, hardware/device session, API call, cluster deployment or runtime validation executed.
- Confidence: high for documented project purpose/features; medium for compatibility and dependency interpretation.

## Project purpose

Jprotobuf-rpc-socket is a Java RPC framework built on Netty and JProtobuf. It provides client proxies and server transports for invoking Java service methods over a protobuf-based binary protocol, with annotation-driven message serialization that can avoid maintaining separate `.proto` IDL definitions for supported Java classes.

## Why this project is used

Java services use it to expose RPC interfaces and generate clients with less protobuf boilerplate, while relying on Netty networking, configurable timeouts/thread pools, optional Spring integration and optional service registry modules.

## Core features

- **Annotation-driven protobuf serialization:** Uses `@Protobuf` annotations on Java fields to define message serialization metadata, and `@ProtobufRPC` on client service methods to identify the remote service and method.
- **Dynamic typed client proxies:** ProtobufRpcProxy creates a dynamic proxy implementing a Java service interface and dispatches annotated methods through the RPC client transport.
- **Netty RPC server/client:** RpcServer uses Netty ServerBootstrap/event-loop groups and a registered service registry; RpcClient provides the client transport and channel/pipeline integration.
- **Blocking and asynchronous invocation:** Proxy code includes Future/CompletableFuture-based method result types and timeout/exception-handling paths, in addition to synchronous invocation examples.
- **Service registration and invocation:** Service implementations are registered with RpcServiceRegistry and annotated with `@ProtobufRPCService`; the server publishes the registered service on a configured port.
- **Spring integration:** Separate Spring modules provide proxy beans and server/client integration for Spring-based applications.
- **Optional Redis service registry:** A separate `jprotobuf-rpc-registry-redis` module provides Redis-backed registry-related integration; it is not required by every RPC deployment.
- **Interceptors, attachments and management:** The core exposes invocation interceptors, client/server attachment handlers, exception handling and a lightweight HTTP server/status endpoint.

## Technology stack

- Languages: Java
- Frameworks/libraries: Netty 4.1.45.Final; JProtobuf 2.4.14; Jprotobuf RPC common 1.9; Spring Framework 4.3.30.RELEASE (integration modules)
- Dependencies: io.netty:netty-all, com.baidu:jprotobuf, com.baidu:jprotobuf-rpc-common, org.apache.commons:commons-pool2 2.6.2, org.xerial.snappy:snappy-java 1.1.7.2, javax.servlet:servlet-api 2.4 (provided), org.slf4j:slf4j-api 1.7.2, Jedis 2.0.0 (Redis registry module)
- Build/package tools: Maven multi-module parent project; maven-compiler-plugin 3.0; Maven source/Javadoc plugins; Java 8 source/target level
- Runtimes: Java 8 source/target compatibility
- Databases/storage: Redis is an optional registry module dependency; the RPC core is not itself a database
- Infrastructure: Netty event loops and TCP sockets; Optional Redis service registry; Optional Spring container integration
- Platforms: JVM server and client applications

## Setup and usage

- Declare message fields with `@Protobuf`, define a Java service interface and annotate remote methods with `@ProtobufRPC(serviceName=..., onceTalkTimeout=...)`.
- Create a RpcClient and ProtobufRpcProxy for the interface, set the target port/address and obtain the dynamic proxy instance; the README includes an EchoService example.
- Implement the server-side method and annotate it with `@ProtobufRPCService`, register the implementation with RpcServer/RpcServiceRegistry and start the server on the intended port.
- Build the Maven multi-module repository with `mvn package` as documented. Optional Spring and Redis registry modules are separate artifacts.
- README examples, parent/core POMs, ProtobufRpcProxy.java and RpcServer.java were inspected; no Maven build, client/server process, network call, Redis registry or throughput test was run.

## Limitations and caveats

- The README's throughput/QPS numbers are historical author-reported benchmarks from a specific same-host test environment; they are not current independently reproduced benchmarks.
- The parent POM pins older dependencies (Netty 4.1.45.Final, Spring 4.3.30, Jedis 2.0.0, older Maven plugins) and Java 8 source/target; review security and compatibility before production use.
- This project uses its own JProtobuf wire/service conventions and annotations; interoperability with arbitrary protobuf/gRPC services should not be assumed without protocol compatibility testing.
- The optional Redis registry and Spring modules are separate integrations, not mandatory components of the RPC core.
- No build, multi-node RPC exchange, timeout/failure test, security review or performance benchmark was performed.

## Evidence and provenance

- Upstream README: https://github.com/baidu/Jprotobuf-rpc-socket/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `58bb2eb10d4d2a722533f8a058ba4a5e4178c376`
- Manifests/build metadata inspected: pom.xml, jprotobuf-rpc-core/pom.xml, jprotobuf-rpc-core-spring/pom.xml, jprotobuf-rpc-core-spring2/pom.xml, jprotobuf-rpc-registry-redis/pom.xml
- Selected implementation files inspected: pom.xml, jprotobuf-rpc-core/pom.xml, jprotobuf-rpc-core/src/main/java/com/baidu/jprotobuf/pbrpc/client/ProtobufRpcProxy.java, jprotobuf-rpc-core/src/main/java/com/baidu/jprotobuf/pbrpc/transport/RpcServer.java, jprotobuf-rpc-core/src/main/java/com/baidu/jprotobuf/pbrpc/transport/RpcClient.java, jprotobuf-rpc-registry-redis/pom.xml, jprotobuf-rpc-core-spring/pom.xml
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, integration, security, deployment or performance audit.
