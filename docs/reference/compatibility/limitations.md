---
navigation_title: Limitations
description: Limitations of {{edot}} compared to classic Elastic data collection mechanisms.
applies_to:
  stack:
  serverless:
    observability:
products:
   - id: cloud-serverless
   - id: observability
   - id: edot-collector
   - id: edot-sdk
---

# Limitations of {{edot}}

{{edot}} come with a new way of ingesting data in OTel-native way and format. Elastic is actively improving OTel-native data support within Elastic solutions, contributing popular Elastic features to the contrib OpenTelemetry projects and aligning concepts with OpenTelemetry.

While {{edot}} and OTel-native data collection already covers most of the core Observability use cases, the following limitations apply compared to data collection with classic Elastic data ingestion components.

## When to use the classic {{stack}} ingestion components instead of {{edot}}

{{edot}} already supports most core observability use cases, but in some scenarios, you may prefer to use classic Elastic ingestion components, such as {{agent}} ({{product.fleet}}-managed), {{product.apm-agent}} or {{product.apm-server}}:

* {applies_to}`edot_browser: preview 0.1-0.5, ga 1.0+` **Real user monitoring (RUM):** [EDOT Browser](elastic-otel-rum-js://reference/edot-browser/index.md) provides OTel-native browser instrumentation, but the {{kib}} **User Experience** app only shows data from the classic Elastic {{product.apm}} [browser agent](apm-agent-rum-js://reference/index.md). If you rely on the User Experience app, continue using the classic browser agent. EDOT Browser also has fewer stable configuration options than the classic agent. Refer to [EDOT Browser limitations](elastic-otel-rum-js://reference/edot-browser/index.md#limitations) for other differences from the classic agent.
* **Universal profiling:** This capability is currently only supported in the classic stack.
* **Existing integrations and dashboards:** Many prebuilt Elastic integrations and dashboards are designed for ECS-formatted data and may not work as expected with the OpenTelemetry semantic conventions without customization.
* **Managed processing of logs:** Elastic doesn't provide curated, centralized {{es}} ingest pipelines for OTel-native data. Process logs in the Collector instead, or define your own ingest pipeline. Refer to [Centralized parsing and processing of data](#centralized-parsing-and-processing-of-data) for more information.
* **Tail-based sampling (TBS):**  
If you need the full tail-based sampling capabilities of APM Server, use APM Server with an {{es}} output. {{edot}} does not provide managed TBS. You can run TBS in a self-managed {{agent}} or any contrib OTel Collector and ingest the sampled traces into Elastic with some caveats - refer to [Tail-based sampling limitations](#tail-based-sampling-tbs) for more information.

Refer to [{{edot}} data streams compared to classic {{product.apm}}](../compatibility/data-streams.md) for an overview of how these ingestion paths differ.

## Centralized parsing and processing of data

Elastic doesn't provide managed, centralized processing of OTel-native data. OTel-native data streams don't come with curated [{{es}} ingest pipelines](docs-content://manage-data/ingest/transform-enrich/ingest-pipelines.md) that parse and enrich your data for you.

To process your OTel data, for example to parse logs data, route data to data streams, and so on, use [Collector processors](https://opentelemetry.io/docs/collector/configuration/#processors), [`filelogreceiver` operators](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/pkg/stanza/docs/operators/README.md#what-operators-are-available) and other OTel-native processing capabilities.

Refer to [these examples](elastic-agent://reference/edot-collector/config/configure-logs-collection.md) on how to process log data with {{agent}}.

### Ingest pipelines and dotted field names

You can define your own {{es}} ingest pipeline for OTel data streams, but the OTel-native data format in {{es}} contains dotted field names. With the default `classic` [field access pattern](docs-content://manage-data/ingest/transform-enrich/ingest-pipelines.md#access-source-pattern), processors can't access a field that has a dot in its name. To work around this, you can:

* Transform the dotted field into an object using the [dot expander processor](elasticsearch://reference/enrich-processor/dot-expand-processor.md) before accessing it.
* {applies_to}`stack: ga 9.2+` {applies_to}`serverless: ga` Set `field_access_pattern` to [`flexible`](docs-content://manage-data/ingest/transform-enrich/ingest-pipelines.md#access-source-pattern-flexible) in the pipeline definition. Every processor in that pipeline reads and writes dotted field names directly, so no dot expander step is needed. This also covers field names that would collide when expanded, such as `http.host` and `http.host.name`.

## Infrastructure and host metrics

Due to limitations and gaps in data collection with the contrib OTel `hostmetrics`, there are corresponding limitations with the curated infrastructure and host metrics UIs in Elastic.

| Limitation                                      | Explanation                                                                                                                                                                                                                     |
|------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Host network panels do not display data in some {{product.observability}} UIs. | Due to an contrib limitation, `host.network.*` metrics are not available from OpenTelemetry.                                                                                                                                   |
| Process state is unavailable in OpenTelemetry host metrics. | The `process.state` metric is not present and is assigned a dummy value of "Unknown" in the State column of the host processes table.                                                                                           |
| Host OS version and operating system may show as "N/A". | Although the {{es}} exporter processes resource attributes, it may not populate these values.                                                                                                                            |
| Normalized Load data is missing unless the CPU scraper is enabled. | The `system.load.cores` metric is required for the Normalized Load column in the Hosts table and the Normalized Load visualization in the host detailed view.                                                                    |
| MacOS collectors do not support CPU and disk metrics. | The `hostmetrics receiver` does not collect these metrics on macOS, leaving related fields empty.                    |
| Permission issues may cause error logs for process metrics | The `hostmetrics receiver` logs errors if it cannot access certain process information due to insufficient permissions. |

When collecting host metrics through a distribution of the OTel Collector other than {{edot}}, make sure to turn on required metrics that are otherwise turned off by default. Use the {{agent}} [sample config](elastic-agent://reference/edot-collector/config/default-config-standalone.md) for the `hostmetrics` receiver as reference.

## Metrics data ingestion

### Histogram and counter temporality

Histograms with `delta` [temporality](https://opentelemetry.io/docs/specs/otel/metrics/data-model/#temporality) and counters with `cumulative` temporality are supported in all versions. Support for the following features depends on the deployment type and the {{stack}} version:

| Feature | When not supported |
| --- | --- |
| Histograms stored as [exponential histograms](elasticsearch://reference/elasticsearch/mapping-reference/exponential-histogram.md) | Histograms are stored as T-Digests. |
| Histograms and exponential histograms with `cumulative` temporality | The data points are dropped. Export them with `delta` temporality or convert them with the [`cumulativetodelta` processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/cumulativetodeltaprocessor). |
| Counters with `delta` temporality | Sums with `delta` temporality are stored as gauges. |

Regardless of the deployment type, latency distributions based on histogram values have limited precision due to the fixed boundaries of explicit bucket histograms.

#### {{ecloud}} [temporality-elastic-cloud]

```{applies_to}
serverless: ga
deployment:
  ech: ga
```

$$$managed-otlp-endpoint$$$ On {{ecloud}}, send metrics to the [{{motlp}}](docs-content://reference/managed-inputs/managed-otlp-endpoint.md):

* **{{serverless-full}}:** All three features are supported.
* **{{ech}}:** All three features are supported for deployments running {{stack}} 9.5.3 or later. Deployments running {{stack}} 9.0 through 9.5.2 support none of them. For how the endpoint handles metrics in each version, refer to [Metrics ingestion on {{ech}}](docs-content://reference/managed-inputs/managed-otlp-endpoint.md#metrics-ingestion-on-elastic-cloud-hosted).

#### Self-managed deployments [temporality-self-managed]

```{applies_to}
deployment:
  self: ga
  ece: ga
  eck: ga
```

In self-managed, {{product.cloud-enterprise}}, and {{product.cloud-kubernetes}} deployments, metrics reach {{es}} through the {{es}} OTLP endpoint or the Collector {{es}} exporter. Support depends on the {{stack}} version that stores the data:

* {applies_to}`stack: ga 9.4+` Histograms stored as exponential histograms
* {applies_to}`stack: ga 9.5+` Histograms and exponential histograms with `cumulative` temporality
* {applies_to}`stack: ga 9.5+` Counters with `delta` temporality

% TODO(7963): Remove the gauge sentence from the exporter item once open-telemetry/opentelemetry-collector-contrib#53815 merges and ships in Elastic Agent.

Each ingestion path adds its own conditions:

* $$$es-otlp-endpoint$$$ **[{{es}} OTLP endpoint](docs-content://manage-data/ingest/otlp-endpoint.md#metric-temporality):** Histograms with `cumulative` temporality are rejected if you change the `xpack.otel_data.histogram_field_type` cluster setting from its default, `exponential_histogram`.
* $$$collector-es-exporter$$$ **Collector {{es}} exporter:** The exporter turns on the two histogram features based on the {{es}} version that it detects at startup. Use version 0.165.0 or later of the exporter, which {{agent}} configured as an OTel Collector includes from versions 9.4.10 and 9.5.7, and leave `version_detection.enabled` at its default, `true`. With version detection turned off, the exporter stores histograms as T-Digests and drops histograms with `cumulative` temporality in all versions. Sums with `delta` temporality are stored as gauges in all versions.

### Exemplars

Support for [exemplars](https://opentelemetry.io/docs/specs/otel/metrics/data-model/#exemplars) depends on the ingestion path:

* {applies_to}`stack: ga 9.6+` {applies_to}`serverless: ga` **Native {{es}} OTLP endpoint and {{motlp}}:** Exemplars are stored in `exemplars-*` data streams by default. On {{ech}}, the {{motlp}} requires {{stack}} 9.6 or later. Refer to [Metric exemplars](docs-content://manage-data/ingest/otlp-endpoint.md#metric-exemplars) for details.
* **Collector {{es}} exporter:** Exemplars are discarded when ingesting metrics.

## Limitations on managed Kubernetes environments

Due to limitations with permissions on managed Kubernetes environments, such as GKE Autopilot or AWS Fargate, the default configurations and onboarding flows for {{edot}} don't fully work in those environments. This might result in decreased collection of data and certain observability views not showing that data.

## Limitations with APM

### Allowed characters in service names

The `service.name` must conform to this regular expression: `^[a-zA-Z0-9 _-]+$`. 

Your service name must only contain characters from the ASCII alphabet, numbers, dashes, underscores, and spaces.

### Runtime metrics

There are limitations with visualizing language-specific runtime metrics in the corresponding **Service → Metrics** tab.

Runtime metrics can be ingested and used to create custom dashboards. As a temporary workaround, you can create dashboards from the runtime metrics and attach them as custom dashboards to corresponding services.

## Tail-based sampling (TBS)

If you need the full tail-based sampling capabilities of APM Server, use APM Server with an {{es}} output. {{edot}} does not provide a managed TBS service.

You can run tail-based sampling in a self-managed {{agent}} or any contrib OTel Collector and ingest the sampled traces into Elastic, with these caveats:

* **Metric accuracy:** Counts and rate metrics reflect sampled data, not total volumes. The Elastic APM backend cannot extrapolate totals because the `tailsamplingprocessor` does not send sampling probability metadata.
* **Service map coverage:** Some edges between services may be missing.
* **Impact on SLOs and alerts:** SLOs and alerts that depend on request volume can be biased by sampling.
* **Operational complexity:** You are responsible for reliability, scaling, and tuning.

## Additional information


For backwards compatibility reasons, Kubernetes metrics and host metrics are ingested twice, once in OTel format and once in Elastic Common Schema (ECS) format.
