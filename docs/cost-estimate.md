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


---

## Session 11 - Multi-tenant redesign cost estimate

Status: Proposed planning estimate, not a measured invoice.

### Budget targets

- Original launch budget: USD 60/month.
- Revised Helix Pharma budget: USD 200/month.
- Required reduction in average cost per shipper: 50%.
- Target average cost: USD 100/shipper/month.
- Total budget for 25 shippers: USD 2,500/month.
- Expected event volume: four times today's workload.

The historical Session 10 billing evidence is preserved
above. The redesign estimate uses USD for comparison
with the revised customer budget.

### Measured workload evidence

Measurements collected on 2026-12-15:

| Resource | Observed value |
|---|---:|
| AIR events | 300 |
| OCEAN events | 20,737 |
| Total processed events | 21,037 |
| AIR active event-time hours | 1 |
| OCEAN active event-time hours | 7 |
| AIR events per active hour | 300 |
| OCEAN events per active hour | 2,962.43 |
| Measured BigQuery table storage | 7,934,271 bytes |
| GCS raw archive | 7,669,126 bytes |
| Previously exported raw records | 21,920 |

The existing archive uses five-minute JSONL windows
with multiple events per object.

The observed workload is synthetic and intermittent.
Event-time frequency is not measured ingestion throughput.

### Production sizing assumptions

| Parameter | Planning value |
|---|---:|
| Shippers | 25 |
| Operating hours/month | 730 |
| Baseline events/hour | 3,500 |
| Growth multiplier | 4 |
| V2 events/hour | 14,000 |
| V2 events/month | 10,220,000 |
| Average event payload | 1 KiB |
| Monthly raw event volume | 9.75 GiB |
| Average Dataflow capacity | 4 vCPUs |
| Customer API requests/month | 2,500,000 |
| Operational data retention | 12 months |
| Ordinary raw archive retention | 12 months |
| Helix audit retention | 84 months |
| Secondary recovery regions | 1 |
| Proposed archive batching interval | Up to 10 seconds |
| Planning exchange rate | EUR 1 = USD 1.20 |

The baseline is rounded above the sum of observed
active-hour rates. Continuous operation is assumed
for conservative planning.

The fourfold growth multiplier applies to the entire
platform, not separately to each of the 25 shippers.

The exchange rate is an illustrative planning assumption,
not a current foreign exchange quotation.

### Component calculations

#### Dataflow

Use the historical Frankfurt streaming SKU evidence:

    EUR 6.59 / 65.06 observed vCPU-hours

Projected monthly cost:

    6.59 / 65.06 * 4 * 730 = EUR 295.77 approximately

Converted using the planning exchange rate:

    EUR 295.77 * 1.20 = USD 354.92

Rounded allocation: USD 355/month.

This extrapolates historical CPU, RAM, disk and
Streaming Engine consumption ratios. Actual capacity
and Streaming Engine consumption require load testing.

#### Pub/Sub

Two messaging stages are proposed:

1. Ingress topic.
2. Archived-events topic.

Each stage includes publishing and consumption.

    10,220,000 events * 1 KiB * 4
    = approximately 39 GiB/month

Using an illustrative throughput rate of USD 40/TiB:

    39 / 1024 * 40 = USD 1.52/month

Allocate USD 10/month to allow for metadata, retries,
additional subscriptions and dead-letter traffic.

Actual billable message sizes and request batching
must be validated.

#### Cloud Storage

One object per event would generate approximately
10.22 million monthly archive writes.

The proposed tenant-specific micro-batching approach
has the following nominal upper bound:

    25 tenants * 730 hours * 3600 / 10
    = 6,570,000 batch objects/month

This assumes at most one object per nonempty tenant
window and excludes retries and temporary objects.

At an illustrative Class A operation rate of
USD 0.005 per 1,000 operations:

    6,570,000 / 1000 * 0.005 = USD 32.85

Twelve months of raw event storage:

    9.75 GiB * 12 = 117 GiB

At an assumed USD 0.03/GiB/month:

    117 * 0.03 = USD 3.51/month

Allocate USD 100/month for ordinary archive storage,
object operations, metadata and additional access.

The existing five-minute archive window cannot be
reused unchanged in an archive-first design targeting
60-second freshness.

Durable buffering, batch retries, acknowledgement
handling and archival latency require validation.

#### BigQuery

Assume 10 TiB of monthly analytical query consumption
at a planning rate of USD 8/TiB:

    10 * 8 = USD 80/month

Assume 100 GiB of operational analytical storage
at USD 0.03/GiB/month:

    100 * 0.03 = USD 3/month

Allocate USD 150/month for tenant analytics, ingestion,
storage and query variability.

Use partitioning, clustering, bounded queries and
precomputed results to control analytical consumption.

The separate benchmark allocation covers additional
cross-tenant aggregation and privacy checks.

#### Cloud Run and customer API

Allocate USD 200/month for ingestion and archive writing.

Allocate USD 100/month for the customer API.

These are provisional engineering allowances, not
calculated Cloud Run quotations.

Actual cost depends on request batching, execution time,
allocated CPU and memory, concurrency, minimum instances
and the implementation of durable archive buffering.

The API allocation is included in the full target-state
budget even if implementation is deferred.

#### Helix pharmaceutical requirements

Assuming equal event volume across tenants:

    9.75 GiB / 25 * 84 months
    = approximately 32.76 GiB of original event data

Allow 100 GiB of audit storage to accommodate report
versions, correction history and additional evidence.

At an assumed USD 0.03/GiB/month:

    100 * 0.03 = USD 3/month

Allocate USD 50/month for additional audit storage,
operations, retrieval and retention management.

Allocate USD 100/month for incident persistence,
scheduled escalation and notification infrastructure.

The equal-volume assumption may underestimate Helix's
actual data share. Human on-call staffing is excluded.

#### Disaster recovery and operational support

Allocate USD 200/month for secondary-region storage,
replication, recovery preparation and recovery exercises.

Allocate additional budgets for monitoring, staging,
deployment automation, networking and security.

These are provisional allowances because the exact
regional replication and incident storage configurations
have not yet been selected and priced.

### Refined architecture service coverage

| Service or capability | Existing monthly allocation |
|---|---|
| Cloud Run gateway, archive writer and batch validation | USD 200 |
| Firestore tenant registry and lifecycle administration | Within USD 100 networking and security allowance |
| Scheduled BigQuery SQL and batch loading | Within USD 150 analytics allowance |
| Firestore incident state, Cloud Tasks and escalation handler | USD 100 incident management |
| GCS replication, BigQuery replicas and Firestore exports | USD 200 disaster recovery |
| Remote Terraform state and deployment automation | USD 100 staging and CI/CD |

These allocations are shared budget envelopes, not
additional charges on top of the existing estimate.

The archive writer requires continuously allocated
execution capacity for pull-based processing.
Validate its CPU, memory, instance count and
runtime against the Cloud Run allowance.

Include batch file storage, loading, validation and
recovery in the corresponding service allowances.

The earlier single-customer recommendation evaluated
event-driven Cloud Run processing to avoid dedicated
continuous Dataflow costs.

V2 instead proposes shared Dataflow processing across
25 tenants to support unified streaming, validation,
deduplication and operational analytics.

Sharing capacity changes the cost tradeoff, but does
not establish that Dataflow is cheaper than Cloud Run.
Benchmark both approaches before production approval.

The total planning estimate remains USD 1,938/month.
If measured service consumption exceeds its allowance,
recalculate the model and contingency before approval.

### Estimated monthly cost at 25 shippers

All amounts are USD/month.

| Part | Shared or per shipper | All 25 | Per shipper |
|---|---|---:|---:|
| Dataflow streaming | Shared | 355 | 14.20 |
| Cloud Run ingestion and archive writer | Usage-dependent | 200 | 8.00 |
| Pub/Sub | Usage-dependent | 10 | 0.40 |
| GCS storage and operations | Per shipper | 100 | 4.00 |
| BigQuery storage and analytics | Per shipper | 150 | 6.00 |
| Customer API | Usage-dependent | 100 | 4.00 |
| Market benchmark processing | Shared | 50 | 2.00 |
| Disaster recovery | Mixed | 200 | 8.00 |
| Helix seven-year audit storage | Helix-specific | 50 | 2.00 |
| Incident management | Helix-specific | 100 | 4.00 |
| Monitoring and logging | Shared | 100 | 4.00 |
| Staging, CI/CD and Terraform | Shared | 100 | 4.00 |
| Networking and security | Mixed | 100 | 4.00 |
| **Subtotal** | | **1615** | **64.60** |
| Contingency (20%) | | 323 | 12.92 |
| **Total** | | **1938** | **77.52** |

The per-shipper column represents average allocated
cost, not the actual individual customer invoice.

Helix-specific costs are averaged across the platform
for comparison with the overall budget requirement.

The model excludes routine Kafka/GKE infrastructure
and routine Dataproc clusters from the target state.

### Budget assessment

| Metric | USD |
|---|---:|
| Revised launch budget per shipper | 200.00 |
| Required average redesign cost | 100.00 |
| Projected average redesign cost | 77.52 |
| Total budget for 25 shippers | 2500.00 |
| Projected monthly total | 1938.00 |
| Remaining budget headroom | 562.00 |

Projected reduction against the revised launch budget:

    (200 - 77.52) / 200 * 100 = 61.24%

The preliminary planning model is within the required
budget and leaves 22.48% headroom.

This is not a demonstrated reduction against a
measured production invoice.

### Marginal cost of shipper 26

Assume an ordinary additional shipper with average
traffic, no additional pharmaceutical requirements
and sufficient existing shared processing capacity.

| Additional component | USD/month |
|---|---:|
| Ingestion and archive processing | 8.00 |
| Pub/Sub | 0.40 |
| GCS | 4.00 |
| BigQuery | 6.00 |
| Customer API | 4.00 |
| Disaster recovery | 8.00 |
| Networking and security | 4.00 |
| Subtotal | 34.40 |
| Contingency (20%) | 6.88 |
| **Marginal cost** | **41.28** |

The mixed recovery and networking allocations are
treated as proportional for conservative estimation.

Projected total for 26 shippers:

    1938 + 41.28 = USD 1979.28/month

Projected average:

    1979.28 / 26 = USD 76.13/shipper/month

If additional processing capacity is required, the
marginal cost increases in discrete capacity steps.

For example, adding two average Dataflow vCPUs
would add approximately USD 177.50 before contingency.

Including contingency, the marginal cost in that
scenario becomes approximately USD 254.28/month.

### Sensitivity analysis

Hold all non-Dataflow allocations constant at
USD 1,260/month and retain 20% contingency.

| Average Dataflow vCPUs | Total USD/month | USD/shipper | Budget result |
|---|---:|---:|---|
| 2 | 1725.00 | 69.00 | Within |
| 4 | 1938.00 | 77.52 | Within |
| 8 | 2364.00 | 94.56 | Within |
| 16 | 3216.00 | 128.64 | Over |

The 8-vCPU scenario leaves only USD 136/month
of budget headroom.

The 16-vCPU scenario exceeds the budget by USD 716.

This isolates processing capacity sensitivity.
It does not represent a complete traffic-growth model,
because other usage-dependent costs are held constant.

### Cost controls

- Remove routine Kafka/GKE infrastructure after migration.
- Replace SQL-compatible Dataproc workloads with BigQuery.
- Share streaming capacity across tenants.
- Monitor Dataflow autoscaling and worker utilization.
- Use bounded and partitioned analytical queries.
- Precompute frequently requested API results.
- Monitor archive object counts and operation costs.
- Apply approved storage lifecycle and retention policies.
- Keep staging capacity smaller than production.
- Configure production budgets and cost alerts.
- Review actual cost allocation by tenant.

Budget alerts are notifications, not hard spending caps.

### Pricing references

Official Google Cloud pricing documentation:

- Dataflow: https://cloud.google.com/dataflow/pricing
- Pub/Sub: https://cloud.google.com/pubsub/pricing
- Cloud Storage: https://cloud.google.com/storage/pricing
- BigQuery: https://cloud.google.com/bigquery/pricing
- Cloud Run: https://cloud.google.com/run/pricing
- Cloud Monitoring: https://cloud.google.com/stackdriver/pricing
- Firestore: https://cloud.google.com/firestore/pricing
- Cloud Tasks: https://cloud.google.com/tasks/pricing

Historical Dataflow rates are taken from the Session 10
Frankfurt billing evidence documented above.

Other unit rates are illustrative planning inputs.
The links identify pricing sources for subsequent
regional quotation and configuration validation.

### Limitations and approval conditions

- No production load test has been performed.
- Synthetic traffic may not represent customer workloads.
- Dataflow capacity and autoscaling remain unverified.
- Several service costs are engineering allowances.
- Exact Frankfurt and secondary-region prices require
  confirmation before production approval.
- The archive batching mechanism requires validation.
- Recovery configuration and replication costs remain
  provisional.
- Seven-year retention requires an approved exception
  to the ordinary tenant deletion requirement.
- Human on-call staffing, engineering salaries, taxes
  and third-party notification subscriptions are excluded.
- Temporary migration and dual-running costs are excluded
  from the steady-state estimate and must be planned
  separately.
- No promotional credits or discounts are assumed.
- Carrier reliability is not guaranteed by infrastructure.

### Conclusion

The proposed shared multi-tenant architecture has
a preliminary steady-state budget of USD 1,938/month
for 25 shippers, including 20% contingency.

The average projected cost of USD 77.52 per shipper
is below the required USD 100 target.

The estimated marginal cost of an ordinary 26th shipper
is USD 41.28/month without shared capacity expansion.

The redesign is financially promising under these
assumptions, but affordability, freshness, availability,
recovery and tenant isolation must be demonstrated
before production approval.
