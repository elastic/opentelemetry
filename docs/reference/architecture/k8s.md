---
navigation_title: Kubernetes environments
description: Recommended {{edot}} architecture for Kubernetes environments.
applies_to:
  stack:
  serverless:
    observability:
products:
  - id: cloud-serverless
  - id: observability
  - id: edot-collector
---

# Kubernetes environments

In Kubernetes environments, deploy OpenTelemetry Collectors as [edge](index.md#understanding-edge-deployment) collectors within your cluster where your applications are running. The recommended architecture includes different types of collectors deployed as various Kubernetes resource types (DaemonSets, Deployments) to handle specific collection needs.

Collectors deployed in these edge environments have several main purposes:

1. The collection of node-level logs and infrastructure metrics through DaemonSet collectors running on each node.
2. The collection of cluster-level metrics through a dedicated Cluster collector.
3. Enriching application telemetry from OTel SDKs with corresponding host and Kubernetes resource attributes.
4. Centralizing data through a gateway collector before sending to the Elastic backend.

To choose which Collector to run at the edge on Red Hat OpenShift, refer to [Red Hat OpenShift](../compatibility/collectors.md#red-hat-openshift).

## Types of collectors

The recommended OTel architecture for Kubernetes clusters includes a set of OpenTelemetry collectors in different forms.

### DaemonSet collectors

The Collector as a DaemonSet resource kind, deploys an instance on each Kubernetes node as an [edge collector](index.md#understanding-edge-deployment) (close to your data sources) to collect node-local logs and host metrics.

The DaemonSet collectors can also funnel and enrich telemetry from applications instrumented with OTel SDKs and running on corresponding nodes.

That Collector enriches the application telemetry with resource information such as host and Kubernetes metadata.

All data is then sent through OTLP to the gateway Collector running in the cluster.

### Cluster collector

The Cluster collector is a Deployment resource kind that collects Kubernetes cluster-level metrics and sends them to the gateway Collector using OTLP.

This instance of the collector helps with collecting cluster level metrics which otherwise would be duplicated by the DaemonSet instances.

### Gateway collector (on edge)

The gateway Collector deployed in the Kubernetes cluster centralizes OTel data from the DaemonSet and Cluster collectors. This gateway collector runs as part of your edge environment, not as part of the Elastic backend. It can be any OpenTelemetry Collector distribution as long as it forwards data using OTLP to the appropriate backend endpoint:

- For {{serverless-full}} and {{ech}}: Sends OTLP data to the Managed OTLP Endpoint.
- For self-managed, ECE, and ECK: Sends OTLP data to {{agent}} configured as an OTel Collector and deployed as a gateway on the backend side (refer to [backend architecture](index.md#understanding-the-elastic-observability-backend)).

## Deployment scenarios

The following sections outline the recommended architectures for different Elastic deployment scenarios.

::::{note}
{{product.observability}} is technically compatible with setups that are fully based on contrib OTel components, as long as the ingestion path follows the recommendations outlined in following sections for the different Elastic deployment options.
::::

:::::{applies-switch}

::::{applies-item} serverless:
{{serverless-full}} provides a [Managed OTLP Endpoint](docs-content://reference/managed-inputs/managed-otlp-endpoint.md) for ingestion of OpenTelemetry data.

![K8s-Serverless](../images/k8s-serverless.png)

For a Kubernetes setup, the gateway Collector in your cluster sends OTLP data directly to the Managed OTLP Endpoint. There is no need for an {{agent}} deployed as a gateway on the backend side. You can optionally deploy an {{agent}} as a gateway in your edge environment if you need additional processing before data reaches the Managed OTLP Endpoint.
::::

::::{applies-item} ech:

:::{note}
You need an {{ech}} deployment version 9.0 or later.
:::

{{ech}} provides a [Managed OTLP Endpoint](docs-content://reference/managed-inputs/managed-otlp-endpoint.md) for ingestion of OpenTelemetry data.

For a Kubernetes setup, the gateway Collector in your cluster sends OTLP data directly to the Managed OTLP Endpoint. There is no need for an {{agent}} deployed as a gateway on the backend side.

![K8s-ech](../images/k8s-ech.png)
::::

::::{applies-item} { eck:, ece:, self: }
With a self-managed deployment, you need an {{agent}} deployed as a gateway in your {{product.observability}} backend (not in the Kubernetes cluster). This backend gateway receives OTLP data from the Kubernetes gateway Collector and ingests it into {{es}}.

![K8s-self-managed](../images/k8s-self-managed.png)

The backend gateway processes {{product.apm}} data and logs to improve latency on solution UIs before ingesting into {{es}}.

The Kubernetes cluster components (DaemonSet collectors, Cluster collectors, gateway collector, and OTel SDKs) can all use fully vendor-agnostic or upstream OpenTelemetry components. Only the backend gateway needs to be either an {{agent}} or a [custom, {{edot}}-like Collector](elastic-agent://reference/edot-collector/custom-collector.md) containing the [required components and preprocessing pipelines](elastic-agent://reference/edot-collector/config/default-config-k8s.md#direct-ingestion-into-elasticsearch).

:::{note}
Compared to [Elastic's classic ingestion paths](docs-content://solutions/observability/apm/use-opentelemetry-with-apm.md) for OTel data, when you deploy {{agent}} as a gateway, you no longer need {{product.apm-server}}.

Refer to [{{edot}} data streams compared to classic {{product.apm}}](../compatibility/data-streams.md) for a detailed comparison of data streams, mappings, and storage models.
:::

::::

:::::