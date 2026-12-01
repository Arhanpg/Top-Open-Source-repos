# Archiving & Visualization Demo — Industrial Edge Time-Series Pipeline

- **Company association:** Siemens (published in the product-specific [industrial-edge](https://github.com/industrial-edge) GitHub account)
- **Upstream:** [industrial-edge/archiving-and-visualization](https://github.com/industrial-edge/archiving-and-visualization)
- **Default branch inspected:** `main`
- **Review status:** Manual README and Docker Compose review
- **License:** MIT
- **Evidence:** [README](https://github.com/industrial-edge/archiving-and-visualization/blob/main/README.md) · [docker-compose.yml](https://github.com/industrial-edge/archiving-and-visualization/blob/main/docker-compose.yml)

## What the repository is about

Archiving & Visualization is a demo Industrial Edge application built around a bottle-filling process. It collects PLC datapoints, transfers them through the Industrial Edge Databus, stores them in InfluxDB and visualizes the resulting time series with InfluxDB dashboards.

The README describes a data path from an S7-1500 PLC through an OPC UA Connector application to the internal MQTT-based Databus, then into an MQTT client called data-collector and an InfluxDB database.

## Why operators and developers use it

The demo illustrates an edge data-collection architecture for industrial telemetry. It provides a reference for connecting PLC data acquisition, message-bus transport, time-series persistence and dashboard visualization on an Industrial Edge deployment.

## Core features documented upstream

1. **PLC datapoint collection:** collects process values from an S7-1500 PLC using the OPC UA Connector application.
2. **Databus publication:** the connector publishes selected datapoints to the Industrial Edge Databus, described as an internal MQTT broker.
3. **MQTT subscription:** an MQTT client component (`data-collector`) subscribes to Databus topics.
4. **Time-series storage:** collected values are written into an InfluxDB database.
5. **Dashboard visualization:** time-series values can be plotted using InfluxDB dashboards.
6. **Containerized components:** Docker Compose coordinates the MQTT service and InfluxDB database with persistent volume storage and application networks.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Industrial data source | S7-1500 PLC |
| Device protocol / connector | OPC UA Connector |
| Messaging | Industrial Edge Databus (internal MQTT broker) |
| Data collector | MQTT client service |
| Time-series database | InfluxDB 2.6.1 Alpine image in inspected Docker Compose |
| Deployment | Docker and Docker Compose |
| Dashboard | InfluxDB dashboard functionality |
| Sample process | Bottle-filling / tank application datapoints |

## Deployment prerequisites and configuration cautions

The README lists Windows or Linux, Docker, Docker Compose, Industrial Edge App Publisher, Industrial Edge Management/Virtual Device components, OPC UA Connector, Databus and TIA Portal as prerequisites. The specific versions listed are part of the README's documented example and should be checked against the current Siemens product releases.

The inspected Compose file includes sample initialization credentials and a Databus token in its environment configuration. These values are examples, not production secrets; replace them, use secret handling appropriate to the deployment and restrict access to the database and application networks before using this architecture outside a disposable lab.

## Practical fit

This project is useful as a learning and reference deployment for edge-to-database industrial telemetry: PLC → OPC UA connector → MQTT Databus → collector → InfluxDB → dashboard. It is a demo application, not a general industrial historian or a turnkey production-hardening package.

## Review boundary

This brief is based on the upstream README and docker-compose.yml. The individual container build contexts, PLC project, InfluxDB dashboards, security configuration and live device integration were not built or tested.

## Upstream references

- [Repository](https://github.com/industrial-edge/archiving-and-visualization)
- [README](https://github.com/industrial-edge/archiving-and-visualization/blob/main/README.md)
- [Docker Compose](https://github.com/industrial-edge/archiving-and-visualization/blob/main/docker-compose.yml)
- [Overview documentation](https://github.com/industrial-edge/archiving-and-visualization/blob/main/docs/overview.md)
