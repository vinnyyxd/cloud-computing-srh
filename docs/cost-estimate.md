# Cost estimate

Launch customer: Helix Pharma (SHP07)

- Customer budget: USD 60 per month
- Configured GCP budget: EUR 60 per month
- Freshness target: 60 seconds
- Shipment reliability target: 99% per lane
- Transport mode: AIR
- Deployment region: europe-west3 (Frankfurt)

The billing account uses EUR. The configured EUR 60 budget
is a nominal local-currency equivalent, not a currency
conversion of the customer's USD 60 requirement.

## What you've spent so far

Source: Google Cloud Billing Reports for project
`cc-varun-515116`, covering 16 November to 12 December 2026,
grouped by service.

Gross usage costs are reported separately from applicable
savings and promotional credits.

| Service | Gross usage cost (EUR) | What it was |
|---|---:|---|
| Compute Engine | 2.34 | Compute infrastructure and associated resources |
| Kubernetes Engine | 36.38 | Zonal GKE cluster management |
| Dataflow | 6.60 | Streaming CPU, RAM, Streaming Engine and disk |
| Dataproc | Not separately reported | Spark batch and streaming experiments |
| BigQuery | 0.00 | Analytical storage and queries |
| Cloud Storage | 0.00 | Raw event archive and pipeline staging |
| Pub/Sub | 0.00 | Managed event messaging |
| App Engine | Not separately reported | Application hosting |
| Networking | 3.78 | Networking resources |
| Cloud Monitoring | 0.08 | Observability usage |
| **Reported total** | **49.19** | **Gross historical usage** |

Billing report summary:

- Gross usage cost: EUR 49.19.
- Remaining selected savings: EUR 40.17.
- Filtered subtotal excluding promotional credits: EUR 9.02.
- The displayed service rows sum to EUR 49.18; the billing
  report total is EUR 49.19 due to displayed precision or
  billing updates.

A displayed EUR 0.00 does not establish that a service will
remain free in production. Services without a separate
billing row are not assumed to have zero production cost.

### Kubernetes cost investigation

The SKU-level report identified Zonal Kubernetes Clusters:

- Observed cluster usage: 401.55 hours.
- Gross SKU cost: EUR 36.39.
- Effective hourly rate: approximately EUR 0.09062.
- Estimated 730-hour monthly management cost: EUR 66.16.

Applicable savings offset the observed cluster management
cost in the historical report.

The projection excludes worker nodes, persistent disks,
networking and other infrastructure.

Scaling the GKE node pool to zero reduces worker compute
consumption but does not remove the cluster itself.

### Dataflow cost investigation

The Session 7 launch script specifies:

- Worker machine type: e2-standard-2.
- Initial worker count: 1.
- Maximum worker count: 1.
- Worker resources: 2 vCPUs and 8 GiB RAM.

Observed Frankfurt streaming SKUs:

| Resource | Observed usage | Gross cost (EUR) |
|---|---:|---:|
| Streaming vCPU | 65.06 vCPU-hours | 4.90 |
| Streaming RAM | 260.44 GiB-hours | 1.01 |
| Streaming Engine | 6.53 compute units | 0.62 |
| Standard persistent disk | 975.89 GiB-hours | 0.06 |
| **Reported total** | | **6.60** |

The individual displayed SKU costs sum to EUR 6.59.
The reported service total is EUR 6.60.

## What it would cost for a month in production

Following the workshop's estimation convention, a month
is modelled as 730 operating hours.

This is an average monthly convention rather than exactly
30 days, which would contain 720 hours.

### Scenario A: Continuous Dataflow streaming

The existing single-worker configuration is extrapolated
using observed historical resource consumption.

Scaling factor:

    (730 hours * 2 vCPUs) / 65.06 observed vCPU-hours

| Part of the platform | What runs | EUR/month |
|---|---|---:|
| Dataflow CPU | 1,460 vCPU-hours | 109.96 |
| Dataflow RAM | 5,840 GiB-hours | 22.67 |
| Streaming Engine | Historical consumption extrapolated | 13.91 |
| Persistent disk | Historical consumption extrapolated | 1.35 |
| **Estimated Dataflow subtotal** | | **147.89** |
| Pub/Sub | Managed event ingestion | Not yet estimated |
| BigQuery | Operational analytics | Not yet estimated |
| Cloud Storage | Raw archive | Not yet estimated |
| Monitoring and networking | Operational support | Not yet estimated |

The quantified Dataflow subtotal is approximately EUR 148
per month before applicable savings.

### Scenario B: Continuous Dataflow plus GKE

| Part of the platform | What runs | EUR/month |
|---|---|---:|
| Dataflow | Single continuous streaming worker | 147.89 |
| GKE | Zonal cluster management | 66.16 |
| **Quantified subtotal** | | **214.05** |
| Kafka workers and disks | Broker infrastructure | Not yet estimated |
| Other managed services | Messaging, analytics and storage | Not yet estimated |

This scenario is an infrastructure comparison, not a
recommendation that Helix Pharma requires both systems.

### Estimation assumptions and limitations

- Historical effective unit prices are used instead of
  invented list prices.
- The worker configuration is taken from the Session 7
  launch script, not independently verified job metadata.
- CPU, RAM, disk and Streaming Engine consumption are
  extrapolated from historical usage ratios.
- Streaming Engine consumption may depend on workload
  characteristics rather than worker runtime alone.
- Estimates exclude future discounts, free-tier benefits,
  promotional credits and unpriced components.
- Actual production traffic volume has not been established.
- The estimates are indicative, not guaranteed invoices.

## Against the budget

The configured monthly budget is EUR 60.

| Scenario | Quantified monthly cost | Above budget |
|---|---:|---:|
| Continuous Dataflow | EUR 147.89 | EUR 87.89 |
| Dataflow plus GKE management | EUR 214.05 | EUR 154.05 |

Continuous Dataflow alone is approximately 2.46 times
the configured budget.

Retaining GKE management alongside Dataflow increases
the quantified subtotal to approximately 3.57 times
the configured budget, before other infrastructure costs.

### Most expensive components

Historically, GKE cluster management was the largest
gross expenditure, representing approximately 74% of
the reported course usage cost.

In the continuous production scenarios, Dataflow is
the largest quantified recurring expense. Streaming
CPU is its dominant observed cost component.

Continuous processing supports timely event handling,
but the existing implementation has not demonstrated
the customer's end-to-end 60-second freshness target.

### What should change first

1. Avoid requiring a continuously running Kafka/GKE
   deployment for the Helix Pharma AIR processing path
   unless a specific requirement justifies it.

2. Retain Pub/Sub as the managed event ingestion layer
   and BigQuery for operational analytics.

3. Evaluate event-driven serverless processing, such as
   Cloud Run functions or a Cloud Run service, for
   validation, transformation and event handling.

4. Preserve raw events in Cloud Storage for replay,
   audit and historical batch processing.

5. Measure event volume, processing latency, duplicate
   handling, failure recovery and actual cost before
   approving a production migration.

Moving away from continuous Dataflow may reduce fixed
processing costs but can introduce cold-start latency,
additional application logic and limitations around
stateful processing, windowing and watermarks.

Removing Kafka/GKE from the production path would also
reduce direct control over broker infrastructure and
Kafka-specific replay and ecosystem capabilities.

These alternatives require validation against the
60-second freshness requirement. No cost or SLA
improvement is claimed without measurement.

### Budget monitoring

A EUR 60 monthly GCP budget has been deployed using
Terraform, with notifications configured for:

- 50% actual expenditure.
- 90% actual expenditure.
- 100% forecast expenditure.

Budget email notifications were observed during
Session 10.

Budget notifications are not a hard spending cap.

The current coursework implementation is retained as
experimental evidence. Production deployment should
remain conditional on demonstrating affordability,
freshness and shipment reliability requirements.
