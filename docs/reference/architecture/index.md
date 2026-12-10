---
navigation_title: Reference Architecture
description: Recommended architectures for {{edot}} with different Elastic deployment options.
applies_to:
  stack:
  serverless:
    observability:
products:
  - id: cloud-serverless
  - id: observability
  - id: edot-collector
---

# {{edot}} reference architecture

The following sections outline the recommended architectures for {{edot}} with different Elastic deployment options.

- [Hosts and VMs](hosts_vms.md)
- [Kubernetes](k8s.md)
- [Kafka-based ingest pipelines](kafka.md)

## Understanding edge deployment

In the context of OpenTelemetry architecture, 'edge' refers to the environment where applications are running: individual hosts, virtual machines, or as daemon sets on Kubernetes nodes. Collectors deployed in these environments perform two primary functions:

1. They gather logs, infrastructure metrics, application traces, profiles, and other telemetry from the local environment.
2. They enrich application telemetry from OpenTelemetry SDKs running on the same host or node with resource metadata, such as host information and Kubernetes attributes.

### Vendor-neutral collector deployments on edge environments

You can use any OpenTelemetry Collector distribution at the edge, including:

- The contrib OpenTelemetry Collector.
- Custom-built Collector distributions.
- {{agent}} configured as an OTel Collector.
- Any shipper capable of sending valid OTLP data.

The only requirement is that collectors deployed on edge environments send data using valid OpenTelemetry Protocol (OTLP) to {{ecloud}} (using managed OTLP endpoint) or to the OTLP receiver of a gateway {{agent}} for self-managed deployments.

While any OTLP-compatible collector works at the edge, using {{edot}} provides a more streamlined experience with:

- Preconfigured components optimized for {{product.observability}}.
- Curated receivers and processors for common use cases.
- Simplified setup and configuration.

## Understanding the {{product.observability}} backend [understanding-the-elastic-observability-backend]

The {{product.observability}} backend is the ingestion and storage layer where your telemetry data is processed, indexed, and made available for analysis. This includes:

- **{{es}}**: Stores and indexes your telemetry data.
- **{{kib}}**: Provides visualization and analysis interfaces.
- **Managed OTLP Endpoint** (for {{serverless-full}} and {{ech}}): A managed ingestion service that receives OTLP data.
- **Gateway Collector** (for self-managed, ECE, and ECK): An {{agent}} deployed as a gateway that serves as the ingestion layer.

:::{note}
When a Collector is deployed as a gateway, it is considered part of the {{product.observability}} backend, not part of the edge deployment. The gateway sits between your edge collectors and {{es}}, acting as a centralized ingestion and preprocessing layer.
:::

### When a gateway is required [when-gateway-mode-is-required]

Whether you need an {{agent}} deployed as a gateway in your Elastic backend depends on your deployment type:

**{{serverless-full}} and {{ech}}**: Edge collectors can send OTLP data directly to the [Managed OTLP Endpoint](docs-content://reference/managed-inputs/managed-otlp-endpoint.md) without requiring a self-managed Gateway Collector. The Managed OTLP Endpoint provides a fully managed ingestion layer as part of the Elastic backend. You can optionally deploy an {{agent}} as a gateway in your edge environment if you need additional processing before data reaches the Managed OTLP Endpoint.

**Self-managed, ECE, and ECK deployments**: An {{agent}} deployed as a gateway is **required as part of your {{product.observability}} backend**. This Gateway Collector exposes the OTLP endpoint that edge collectors send data to, and handles essential preprocessing, including:

- Metrics aggregation for traces and logs, which improves {{product.apm}} UI performance with lower latency.
- Format conversion for optimal storage in {{es}}.

For detailed information about the edge collector and gateway deployment patterns and their specific requirements, refer to [Deployment patterns](elastic-agent://reference/edot-collector/modes.md).

## Limitations

Sending telemetry from EDOT SDKs or edge collectors directly to {{product.apm-server}}'s OpenTelemetry intake endpoint is not supported. While some data may ingest, Elastic doesn't guarantee correctness of attributes, alignment with {{edot}} processing pipelines, enrichment, or troubleshooting coverage.

For supported ingestion, use:
- **{{agent}} deployed as a gateway** for self-managed, ECE, and ECK deployments
- **Managed OTLP Endpoint** for {{serverless-full}} and {{ech}} deployments

