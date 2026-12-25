# microsoft/AzureMonitor-Telegraf

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureMonitor-Telegraf
- Default branch: dev
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:44:49+00:00

## Project purpose

Telegraf is an agent for collecting, processing, aggregating, and writing metrics.

## Why this project is used

Telegraf is an agent for collecting, processing, aggregating, and writing metrics.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Ragel, Ruby, PowerShell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/bigquery, cloud.google.com/go/pubsub, code.cloudfoundry.org/clock, collectd.org, github.com/Azure/azure-event-hubs-go/v3, github.com/Azure/azure-storage-queue-go, github.com/Azure/go-autorest/autorest, github.com/Azure/go-autorest/autorest/adal, github.com/Azure/go-autorest/autorest/azure/auth, github.com/BurntSushi/toml, github.com/Mellanox/rdmamap, github.com/Shopify/sarama, github.com/StackExchange/wmi, github.com/aerospike/aerospike-client-go, github.com/alecthomas/units, github.com/aliyun/alibaba-cloud-sdk-go, github.com/amir/raidman, github.com/antchfx/xmlquery, github.com/antchfx/xpath, github.com/apache/thrift, github.com/aristanetworks/glog, github.com/aristanetworks/goarista, github.com/aws/aws-sdk-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/smithy-go, github.com/benbjohnson/clock, github.com/bitly/go-hostpool, github.com/bmatcuk/doublestar/v3, github.com/bmizerany/assert, github.com/caio/go-tdigest, github.com/cisco-ie/nx-telemetry-proto, github.com/couchbase/go-couchbase, github.com/couchbase/gomemcached, github.com/couchbase/goutils, github.com/denisenkom/go-mssqldb, github.com/dgrijalva/jwt-go/v4, github.com/dimchansky/utfbom, github.com/docker/docker, github.com/dynatrace-oss/dynatrace-metric-utils-go, github.com/eclipse/paho.mqtt.golang, github.com/form3tech-oss/jwt-go, github.com/ghodss/yaml, github.com/go-logfmt/logfmt, github.com/go-ping/ping, github.com/go-redis/redis, github.com/go-sql-driver/mysql, github.com/goburrow/modbus, github.com/goburrow/serial, github.com/gobwas/glob, github.com/gofrs/uuid, github.com/gogo/protobuf, github.com/golang/geo, github.com/golang/protobuf, github.com/golang/snappy, github.com/google/go-cmp, github.com/google/go-github/v32, github.com/gopcua/opcua, github.com/gorilla/mux, github.com/gorilla/websocket, github.com/gosnmp/gosnmp, github.com/grid-x/modbus, github.com/grpc-ecosystem/grpc-gateway, github.com/hailocab/go-hostpool, github.com/harlow/kinesis-consumer, github.com/hashicorp/consul/api, github.com/hashicorp/go-msgpack, github.com/influxdata/go-syslog/v2, github.com/influxdata/influxdb-observability/common, github.com/influxdata/influxdb-observability/otel2influx, github.com/influxdata/influxdb-observability/otlp, github.com/influxdata/tail, github.com/influxdata/toml, github.com/influxdata/wlog, github.com/jackc/pgx/v4, github.com/james4k/rcon, github.com/jmespath/go-jmespath, github.com/kardianos/service, github.com/karrick/godirwalk, github.com/kballard/go-shellquote, github.com/lib/pq, github.com/matttproud/golang_protobuf_extensions, github.com/mdlayher/apcupsd, github.com/microsoft/ApplicationInsights-Go, github.com/miekg/dns, github.com/moby/ipvs, github.com/multiplay/go-ts3, github.com/naoina/go-stringutil, github.com/nats-io/nats-server/v2, github.com/nats-io/nats.go, github.com/newrelic/newrelic-telemetry-sdk-go, github.com/nsqio/go-nsq, github.com/openconfig/gnmi, github.com/openzipkin/zipkin-go-opentracing, github.com/pkg/errors, github.com/prometheus/client_golang, github.com/prometheus/client_model
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plugins/common/shim/example/cmd/main.go, plugins/inputs/execd/shim/example/cmd/main.go, cmd/telegraf/telegraf.go, cmd/telegraf/telegraf_posix.go

## Setup and usage

- Installation:: You can download the binaries directly from the downloads page
- Installation:: or from the releases section.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AzureMonitor-Telegraf/blob/dev/README.md
- README SHA: 2069dcde285a6072e4a17e1089049bd7f2056343
- Manifests: go.mod, Makefile, .pipelines/Makefile
- Sampled source files: plugins/common/shim/example/cmd/main.go, plugins/inputs/execd/shim/example/cmd/main.go, cmd/telegraf/telegraf.go, cmd/telegraf/telegraf_posix.go
- Git tree state: captured
- Evidence fingerprint: bce787145206eae73a803d623ef5feb28fa0650a329e247a09c33b1527457d98

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
