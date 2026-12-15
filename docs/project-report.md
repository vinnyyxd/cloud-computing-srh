
# Project report

**Launch customer:** Helix Pharma (SHP07)
**Platform:** Freight analytics on Google Cloud
**Project:** cc-varun-515116
**Assessment:** Sessions 1–12, December 2026

## 1. Architecture and rationale

Helix Pharma transports pharmaceuticals by air, with shipment visibility required within 60 seconds and an on-time arrival target of 99% across every lane. The original monthly cloud budget was USD 60.

I developed a freight analytics platform capable of handling both AIR and OCEAN shipment events. AIR events are received through an App Engine webhook, which validates and publishes them to Pub/Sub. Independent subscriptions allow raw BigQuery ingestion, debugging and Dataflow processing to operate separately.

OCEAN events are received through Kafka, hosted on GKE. Apache Beam on Dataflow consumes events from both messaging systems, validates them, removes duplicates using event IDs, archives raw data in Cloud Storage and writes processed records to BigQuery. The `live_status` view provides the latest recorded shipment status.

Historical carrier reliability is calculated using Dataproc Spark, whilst Databricks provides a separate environment for Delta Lake and machine learning experiments.

Infrastructure is managed through Terraform, with GitHub Actions validating Terraform and Python code. Cloud Monitoring provides visibility into backlog age, undelivered messages and processing lag.

Separating ingestion, processing, storage and analytics allows individual components to evolve independently.

Given Helix Pharma's reliance on air freight, I selected a lightweight Lambda architecture as the proposed production direction, comprising managed Pub/Sub, event-driven Cloud Run processing, BigQuery and scheduled historical processing. This would remove the need for dedicated Kafka infrastructure on the AIR-only path.

Whilst the coursework architecture was implemented and tested component by component, the proposed Cloud Run alternative has yet to be deployed or validated.

See [architecture and deployment instructions](../README.md).

## 2. Service choices and trade-offs

### Kafka versus Pub/Sub

Kafka demonstrated partition ordering, replication, consumer groups, failover and offset replay. Although these capabilities are valuable, hosting Kafka on GKE introduces additional operational responsibilities and costs associated with broker management, persistent storage and cluster maintenance.

Pub/Sub was considered more suitable for Helix Pharma, given the lower operational overhead of managed messaging. Session 6 recorded an average event-to-publish delay of approximately 97 ms, although this measurement excludes downstream processing.

GKE management alone would cost an estimated EUR 66.16 per month, before applicable savings and worker costs.

### Lambda versus Kappa

During Session 8, I compared rebuilding historical OCEAN reliability from Cloud Storage using Spark with replaying Kafka events through Dataflow.

The batch rebuild took approximately 3 minutes, whereas replay took approximately 23 minutes and 45 seconds. All 18 recognised carrier/date groups matched, with the batch result containing one additional NULL group.

In this particular experiment, Lambda proved approximately 7.9 times faster. Whilst this supports retaining separate live and historical processing, it does not establish that Lambda is universally faster.

The principal trade-off is the need to maintain consistent transformation logic across both processing paths.

### BigQuery versus Databricks

I selected BigQuery as the primary analytical platform because it integrates with the existing GCP pipeline and supports operational SQL queries without requiring a dedicated analytics cluster.

Databricks proved useful for historical processing, Delta Lake time travel, restoration and MLflow tracking. Nevertheless, it is not essential to the live customer path, and the Free Edition experiments do not establish commercial production costs.

See the [architecture decision records](adr/).

## 3. What I tried, what failed and what I changed

**Kubernetes and Kafka:** I tested container deployment, self-healing, scaling, rollout, rollback and broker failover, alongside Kafka replay and independent consumer groups. Although these experiments demonstrated the required functionality, they also highlighted the operational burden of dedicated infrastructure.

**Event processing:** The initial transformation logic handled malformed events inadequately, relied on processing time rather than event time, and deduplicated records using shipment IDs. I revised the validation, timestamp extraction and deduplication logic to use event IDs for deduplication. All 13 transformation tests subsequently passed.

**Streaming aggregation:** Whilst live event freshness reached 3 seconds in one observation, departure aggregations exhibited approximately 10 minutes of lag. Watermark behaviour may account for this discrepancy, although the underlying cause has not been confirmed.

**Schema evolution:** The Databricks archive contained 21,920 records, of which 883 were version-2 records with renamed fields. These were excluded by the strict Silver transformation, demonstrating the importance of explicit schema compatibility and normalisation.

**Machine learning:** Across 2,602 historical OCEAN shipments, incorporating carrier information improved test accuracy from 54.93% to 72.86%. However, this observational result cannot be generalised directly to Helix Pharma's AIR shipments.

**Continuous integration:** I deliberately introduced a Terraform formatting error on a separate branch to verify that CI would reject an invalid change. The checks failed as expected and passed following correction. The pull request was subsequently merged, and the CI checks on the main branch passed.

**Operational monitoring:** Using a temporary 180-second backlog threshold, I published a synthetic message. An incident and email notification followed approximately 10 minutes later. I then removed the test message, verified recovery and reinstated the 60-second threshold.

These experiments informed the proposed simpler production architecture, whilst demonstrating the distinction between functional validation and sustained service-level guarantees.

## 4. Meeting the targets: freshness, reliability and budget

| Target | Observed result | Assessment |
|---|---|---|
| Freshness: 60 seconds | 3-second point observation | Sustained SLA unverified |
| Reliability: 99% per lane | 96.97%–97.67% | Not met |
| Original budget: USD 60/month | Continuous coursework design exceeds the budget | Not demonstrated |

### Freshness

Session 7 recorded the age of the latest BigQuery event at 3 seconds. Although encouraging, this isolated observation does not establish a sustained end-to-end latency distribution or a customer-specific percentile.

The monitoring policy raises an alert when the oldest unacknowledged message on the AIR Dataflow subscription exceeds 60 seconds for 60 seconds. Owing to monitoring delays, detection before an SLA breach cannot be guaranteed.

### Reliability

Session 10 reproduced the original historical results:

| Lane | On time / total | Reliability |
|---|---:|---:|
| ICN to FRA | 32/33 | 96.97% |
| SIN to LHR | 41/42 | 97.62% |
| HKG to LAX | 42/43 | 97.67% |

Overall, 115 of 118 shipments arrived within the 24-hour tolerance, corresponding to a reliability figure of 97.46%.

An exact timestamp comparison confirmed the original whole-hour calculation. Despite being relatively close to the required threshold, none of the three lanes meets the target.

A separate streaming sample comprised nine shipments that had arrived, eight of which had no recorded delay. The resulting 88.89% indicator is based on a different definition and should not be treated as a substitute for the historical KPI.

The platform therefore improves visibility into carrier delays but cannot, in itself, guarantee physical carrier punctuality.

See [customer metrics](metrics.md).

### Budget

Between 16 November and 12 December, gross cloud expenditure amounted to EUR 49.19. Following reported non-promotional savings, EUR 9.02 remained before promotional credits were applied.

Based on historical effective unit rates and a 730-hour month, continuous Dataflow operation would cost approximately EUR 147.89, with GKE management adding approximately EUR 66.16.

This gives an illustrative combined gross cost of EUR 214.05 per month, excluding other platform costs.

As the billing account operates in euros, the configured monthly budget is EUR 60 rather than an exact conversion of the customer's original USD 60 target.

The immediate cost-reduction priority is therefore to remove unnecessary Kafka/GKE dependencies and evaluate event-driven processing as an alternative to continuous Dataflow on the AIR path.

Although this could reduce operational overhead, it would come at the expense of certain unified streaming and replay capabilities and would require further implementation and testing. Production costs and sustained freshness remain unverified.

See [cost estimate](cost-estimate.md).

## 5. The redesign

The evolution brief requires the platform to accommodate 25 shippers and four times the current event volume, alongside a monthly availability target of 99.5% and a regional RPO of one hour.

Rather than replacing the platform entirely, V2 retains Pub/Sub, Dataflow, Cloud Storage, BigQuery and monitoring, whilst removing routine dependencies on Kafka/GKE, App Engine and Dataproc.

Authenticated Cloud Run ingestion, archive-first processing and tenant-specific datasets and archives would allow processing infrastructure to be shared without compromising customer data isolation. Automated onboarding and offboarding address the 30-day deletion requirement.

Routine Spark analytics would be replaced by scheduled BigQuery SQL. Separate staging and production environments, remote Terraform state, reviewed deployments and runbooks would support the expanded engineering team.

Regional managed services and secondary-region recovery copies would reduce reliance on a single zone. A regional RTO of two hours is proposed, subject to recovery testing.

The customer API would provide authenticated, tenant-scoped access with quotas, with delivery timing subject to agreement. Daily benchmarks would be produced through restricted aggregation and privacy suppression controls.

For Helix Pharma, original events and traceable report corrections must be retained for seven years. Firestore incident state and Cloud Tasks escalation would support acknowledgement by a named person within ten minutes. Retention exceptions and staffed, round-the-clock on-call coverage require approval.

The estimated monthly cost amounts to USD 1,938 for 25 shippers, equivalent to USD 77.52 per shipper. This compares favourably with the revised launch budget of USD 200 and the redesign target of USD 100. An additional shipper would cost an estimated USD 41.28, provided sufficient shared processing capacity is available.

Migration is planned over six weeks, covering preparation, historical backfill, parallel processing, controlled cutover and retirement. Reconciliation and rollback gates would safeguard existing data and service continuity. Three weeks of dual running would add an estimated USD 517.81 above the V2 baseline.

The redesign should therefore be regarded as a proposal rather than a production-ready solution. Cost, sustained freshness, availability, recovery, isolation, benchmark privacy and acknowledgement performance would all require validation.

Supporting documents:

- [V2 architecture](architecture/v2.md)
- [Requirement impact analysis](redesign/impact.md)
- [Architecture decisions](adr/)
- [Cost estimate](cost-estimate.md)
- [Migration plan](redesign/migration-plan.md)
