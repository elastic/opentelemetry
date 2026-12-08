---
navigation_title: Elastic Cloud Forwarder for GCP
description: Set up {{edot-cf}} for GCP to bring your GCP logs to Elastic Observability.
applies_to:
  serverless:
    observability: preview
  deployment:
    ech: preview
    self: unavailable
  product:
    edot_cf_gcp: preview
products:
  - id: cloud-serverless
  - id: observability
  - id: edot-cf
---

# {{edot-cf}} for GCP

{{edot-cf}} (ECF) for GCP is a managed data pipeline that sends your Google Cloud logs to {{product.observability}}. It uses Google Cloud Run and Pub/Sub under the hood to receive log events, process them with an OpenTelemetry Collector, and forward them to the {{motlp}}.

## Architecture overview

The architecture for the {{edot-cf}} GCP is as follows:

![{{edot-cf}} GCP overview](../../images/edot-cloud-forwarder-gcp-overview.png)

At a high level, the deployment consists of:

- A Pub/Sub topic and push subscription that receive log events from GCP services or GCS notifications.
- A Cloud Run service running the OpenTelemetry Collector, which transforms and forwards logs.
- An optional GCS bucket used as a landing zone for batch log files (for example, VPC Flow Logs).
- A dead-letter Pub/Sub topic and failure bucket that capture messages that could not be processed after retries.
- An {{product.observability}} endpoint ({{motlp}}) where all processed logs are finally stored and analyzed.

Data flows in the following way:

1. Ingestion: Logs are sent to a Pub/Sub topic (either directly or using a GCS bucket notification).
2. Processing: A push subscription triggers the Cloud Run service, where the OpenTelemetry Collector is running.
3. Forwarding: The service processes the data and exports it to {{ecloud}} using the {{motlp}}.
4. Failure handling: If processing or forwarding still fails after retries, the failed messages are routed to a dead-letter topic and archived in a GCS bucket for future analysis.

## Supported log types

Currently, {{edot-cf}} for GCP supports the following log types:

- Cloud Audit log
- VPC flow log

:::{note}
We are working to support other popular log types and sources. [Contact us](docs-content://troubleshoot/ingest/opentelemetry/contact-support.md) to let us know of any specific requirements that could influence our plans.
:::

## Prerequisites

To collect logs using {{edot-cf}} for GCP, you need the following.

### Elastic requirements

- Access to an {{motlp}}.
- Valid API key with ingest permissions.

To retrieve your {{motlp}} endpoint and generate an API key to authenticate your OTLP shipper, follow the steps for your environment.

:::::{applies-switch}
::::{applies-item} serverless:
**Find your endpoint**

1. Log in to the {{ecloud}} Console.
2. Find your project and select **Manage**.
3. In the **Application endpoints** section, select **OpenTelemetry**.
4. Copy the **Direct endpoint** value.

:::{tip}
Alternatively, from within your project, go to **Add data**, select **Applications**, then **OpenTelemetry**, and copy the endpoint value. The Add data wizard also generates a pre-configured API key for authentication with the {{motlp}}.
:::
::::

::::{applies-item} ech:
**Find your endpoint**

1. Log in to the {{ecloud}} Console.
2. From the home page, find your deployment in **Hosted deployments**, and select **Manage**. Or, on the **Hosted deployments** page, select your deployment.
3. In the **Application endpoints, cluster and component IDs** section, select **Managed OTLP**.
4. Copy the **Direct endpoint** value.
::::
:::::

:::{important}
Trim the API key from `Authorization=ApiKey MYKEYVALUE...` to just `MYKEYVALUE...` before using it as the argument to the `ElasticAPIKey` parameter.
:::

### Terraform

To deploy {{edot-cf}} for GCP you need Terraform. Follow the [Terraform instructions](https://developer.hashicorp.com/terraform/tutorials/gcp-get-started/install-cli) to install it.

You can confirm it is correctly installed by running:

```shell
terraform --version
```

### GCP permissions

Make sure these permissions are set in your Google Cloud project:

:::{dropdown} Project IAM Admin
The principal should be granted the built-in `roles/resourcemanager.projectIamAdmin` role, allowing them to manage IAM policies and roles at the project level.
:::

:::{dropdown} Storage
The following permissions are needed for Cloud Storage management: 
- `storage.buckets.create` 
- `storage.buckets.delete` 
- `storage.buckets.get` 
- `storage.buckets.getIamPolicy`
- `storage.buckets.setIamPolicy`
- `storage.buckets.update`
:::

:::{dropdown} Secret Manager
The following permissions are needed for Secret Manager management: 
- `secretmanager.secrets.create` 
- `secretmanager.secrets.delete` 
- `secretmanager.secrets.get` 
- `secretmanager.secrets.getIamPolicy` 
- `secretmanager.secrets.setIamPolicy` 
- `secretmanager.secrets.update` 
- `secretmanager.versions.access` 
- `secretmanager.versions.add` 
- `secretmanager.versions.destroy` 
- `secretmanager.versions.enable` 
- `secretmanager.versions.get` 
:::

:::{dropdown} Pub/Sub
These permissions are needed for Pub/Sub management: 
- `pubsub.subscriptions.create` 
- `pubsub.subscriptions.delete` 
- `pubsub.subscriptions.get` 
- `pubsub.subscriptions.getIamPolicy` 
- `pubsub.subscriptions.list` 
- `pubsub.subscriptions.setIamPolicy` 
- `pubsub.subscriptions.update` 
- `pubsub.topics.attachSubscription` 
- `pubsub.topics.create` 
- `pubsub.topics.delete` 
- `pubsub.topics.detachSubscription` 
- `pubsub.topics.get` 
- `pubsub.topics.getIamPolicy` 
- `pubsub.topics.setIamPolicy` 
- `pubsub.topics.update` 
:::

:::{dropdown} Cloud Run
The following permissions are needed for Cloud Run management: 
- `run.operations.get` 
- `run.services.create` 
- `run.services.delete` 
- `run.services.get` 
- `run.services.getIamPolicy` 
- `run.services.setIamPolicy` 
- `run.services.update` 
:::

:::{dropdown} Service Account
The following permissions are needed for Service Account management: 
- `iam.serviceAccountKeys.create` 
- `iam.serviceAccountKeys.get` 
- `iam.serviceAccounts.create` 
- `iam.serviceAccounts.delete` 
- `iam.serviceAccounts.get` 
- `iam.serviceAccounts.update` 
- `iam.serviceAccounts.actAs` 
:::

:::{dropdown} Artifact Registry
The following permissions are needed: 
- `artifactregistry.repositories.create` 
- `artifactregistry.repositories.delete` 
- `artifactregistry.repositories.get` 
- `artifactregistry.repositories.getIamPolicy` 
- `artifactregistry.repositories.setIamPolicy` 
- `artifactregistry.repositories.update` 
- `artifactregistry.repositories.downloadArtifacts` 
:::


## Quick start

Follow these steps to get started with {{edot-cf}} for GCP.

:::::{stepper}

::::{step} Authenticate with GCP

You need to be authenticated on the Google project in which you want to deploy {{edot-cf}} for GCP. If you have `gcloud` installed already, run this command:

```shell
gcloud auth application-default login
```

Otherwise, follow [Google instructions](https://docs.cloud.google.com/sdk/docs/install-sdk) for the `gcloud` use and configuration.
::::

::::{step} Configure Terraform
Deploy {{edot-cf}} for GCP using the [Terraform module](https://github.com/elastic/terraform-google-edot-cloud-forwarder). 

First create a providers file, `providers.tf`, then configure the [`google` provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs/guides/getting_started/guides/getting_started):

```ini subs=true
provider "google" {
  project = "[GCP project]"
  region  = "[GCP region]"
}
```

This ensures that you can deploy the Google resources on your project. Then create a new Terraform file, `main.tf`, and add the {{edot-cf}} for GCP module:

```ini subs=true
module "ecf" {
  source = "github.com/elastic/terraform-google-edot-cloud-forwarder?ref=v{{version.terraform-google-edot-cf}}"

  project = "[GCP project]"
  region  = "[GCP region]"

  # multiple simultaneous deployments should have different prefixes
  # otherwise, name collisions and associated failures will occur
  ecf_asset_prefix      = "ecf"
  ecf_exporter_endpoint = "[{{motlp}}]"
  ecf_exporter_api_key  = "[{{motlp}} API key]"
}
```

Refer to the [{{edot-cf}} for GCP Terraform module](https://github.com/elastic/terraform-google-edot-cloud-forwarder) for more details and advanced configuration.

:::{note}
Currently, the Terraform module can only be obtained using the [{{edot-cf}} for GCP public repository](https://github.com/elastic/terraform-google-edot-cloud-forwarder). We are working on publishing it on the Terraform registry.
:::
::::

::::{step} Deploy the module
Deploy the module using these Terraform commands:

```shell
terraform init
terraform apply
```
::::
:::::


## Features

The {{edot-cf}} provides high-throughput, reliable ingestion with built-in observability.

### Flexible ingestion

The {{edot-cf}} supports two primary event-driven ingestion patterns on GCP:

- Direct Pub/Sub: Ideal for logs streamed directly to a Pub/Sub topic by custom applications or other GCP services.
- GCS file notifications: Automatically ingests batch logs (like VPC Flow Logs or Audit Logs) placed in a file into a Google Cloud Storage bucket. The system listens for the `OBJECT_FINALIZE` event, reads the file content, and processes it.

### Reliability

Reliability is built-in to prevent data loss or infinite retry loops.

- Message acknowledgment: The service acknowledges a Pub/Sub message only after successfully forwarding it to Elastic, ensuring that failed messages are automatically placed back in the queue for retry (or sent to the dead letter topic).
- Smart retries: The underlying Pub/Sub subscription is configured with exponential backoff. This prevents overwhelming the service with repeated failed messages during transient issues like network instability.
- Dead letter topic and failure bucket: If a message fails to be processed or forwarded after the configured maximum number of attempts, the {{edot-cf}} guarantees the message is sent to the dead letter topic. Messages sent to the dead letter topic are later archived in a dedicated GCS bucket. This prevents data loss and allows for later inspection.

### Observability and data enrichment

{{edot-cf}} for GCP provides detailed context about its own health and the data it processes.

- Self-telemetry: You can enable the OpenTelemetry collector's internal metrics, allowing you to monitor the service's health.
- Metadata enrichment: By enabling the `include_metadata` option, logs are automatically enriched with context from the Pub/Sub and GCS transport layers, enabling better troubleshooting and correlation:
  - `bucket` and `object`, for logs coming from a GCS bucket.
  - `subscription` and `message_id`.
  - `delivery_attempt`, useful for tracking retries.

### Performance

:::{warning}
This section is still under active development. This guidance is an initial recommendation and might evolve as we refine sizing with {{motlp}}.
:::

Load tests were performed to understand how to run the ECF collector reliably in production. Tests were performed on a single Cloud Run service instance (1 vCPU) processing log files up to about 8MB in size (around 6,000 logs per file).

#### Recommendations

- Start with one ECF instance handling up to 10 concurrent requests. If you need to handle more traffic, add more instances rather than increasing concurrency on a single instance.
- Use at least 512MiB of memory per Cloud Run instance. In our tests at 10 concurrent requests, peak memory usage stayed below ~430MB, so 512MiB provides safe headroom for bursts.
- If your log files are significantly larger than 8MB, or you send many more logs per request, either lower the per‑instance concurrency, allocate more memory per instance, or do both to avoid out‑of‑memory issues.
- ECF forwards each log once. There should not be duplicate data under normal operation.

## Limitations

:::{dropdown} Retry behavior for permanent errors
:open:
The current retry logic treats all failures the same way, whether they're temporary (for example, a brief network issue) or permanent (such as an invalid log format). This means a message that can never be processed successfully will still go through all configured retries before it is finally sent to the dead‑letter topic and archived in the GCS bucket. While this improves resilience against transient failures, it can increase processing costs for messages that were never going to succeed.
:::

:::{dropdown} Memory usage for large log files
:open:
ECF reads each log file fully into memory before forwarding it. As a result, peak memory usage grows with both file size and the number of concurrent requests. Our recommendations (1 vCPU, 512MiB, up to 10 concurrent requests) are based on internal tests with files up to about 8MB (~6,000 logs) each. If you send much larger files or significantly more logs per request, you might need to lower per‑instance concurrency, allocate more memory per instance, or do both to avoid out‑of‑memory issues.
:::

## Remove {{edot-cf}}

To remove {{edot-cf}} for GCP, destroy the resources created by Terraform by running this command:

```shell
terraform destroy
```
