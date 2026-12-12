# Project report

**Launch customer:** Helix Pharma (SHP07)
**Platform:** Freight analytics on Google Cloud
**Project:** cc-varun-515116
**Assessment:** Sessions 1-10, December 2026

## 1. Architecture and why

Helix Pharma transports pharmaceuticals by air and requires
shipment visibility within 60 seconds, 99% on-time arrivals
on every lane and a monthly cloud budget of USD 60.

I built a freight analytics platform supporting both AIR
and OCEAN shipment events. The AIR generator sends events
to an App Engine webhook, which validates and publishes
them to Pub/Sub. Independent subscriptions support raw
BigQuery ingestion, debugging and Dataflow processing.

OCEAN events enter Kafka running on GKE. Apache Beam on
Dataflow consumes both messaging sources, validates events,
deduplicates by event ID, archives raw data in Cloud Storage
and writes processed events to BigQuery. The live_status
view provides the latest recorded shipment status.

Dataproc Spark processes archived data for historical
carrier reliability. Databricks provides a separate
environment for Delta Lake and machine learning experiments.

Terraform manages declared infrastructure, GitHub Actions
validates Terraform and Python code, and Cloud Monitoring
tracks backlog age, undelivered messages and processing lag.

The architecture separates ingestion, processing, storage
and analytics so components can evolve independently.

For Helix Pharma, I selected a lightweight Lambda design
as the proposed production direction: managed Pub/Sub,
event-driven Cloud Run processing, BigQuery and scheduled
historical processing. This removes the need for dedicated
Kafka infrastructure on the AIR-only path.

The coursework architecture was implemented and tested
component by component. The proposed Cloud Run alternative
has not yet been deployed or validated.

See [architecture and deployment instructions](../README.md).

## 2. Service choices and tradeoffs

### Kafka versus Pub/Sub

Kafka demonstrated partition ordering, replication,
consumer groups, failover and offset replay. These are
valuable capabilities, but operating Kafka on GKE introduces
broker management, persistent storage and cluster costs.

Pub/Sub is preferred for Helix Pharma because managed
messaging reduces operational overhead. Session 6 measured
an average event-to-publish delay of approximately 97 ms,
although this excludes downstream processing latency.

Estimated gross GKE management cost alone is EUR 66.16
per month before applicable savings and worker costs.

### Lambda versus Kappa

Session 8 compared rebuilding historical OCEAN reliability
from Cloud Storage using Spark with replaying Kafka events
through Dataflow.

The batch rebuild took approximately 3 minutes, compared
with approximately 23 minutes and 45 seconds for replay.
All 18 recognized carrier/date groups matched, with one
additional NULL group in the batch result.

Lambda was approximately 7.9 times faster in this
experiment. This supports retaining separate live and
historical processing, but does not prove that Lambda is
universally faster.

The tradeoff is maintaining consistent transformation
logic across two processing paths.

### BigQuery versus Databricks

BigQuery is the primary analytical platform because it
integrates with the existing GCP pipeline and supports
operational SQL queries without a dedicated analytics cluster.

Databricks demonstrated valuable historical processing,
Delta Lake time travel, restoration and MLflow tracking.
However, it is not required in the live customer path.

Databricks Free Edition results do not establish commercial
production costs.

See the [architecture decision records](adr/).

## 3. What I tried, what failed, what I changed

**Kubernetes and Kafka:** I tested container deployment,
self-healing, scaling, rollout, rollback and broker failover.
Kafka replay and independent consumer groups were verified.
The experiments demonstrated functionality, but also exposed
the operational burden of managing dedicated infrastructure.

**Event processing:** Initial transformation logic did not
adequately handle malformed events, used processing time
instead of event time, and deduplicated using shipment IDs.
I changed validation, timestamp extraction and deduplication
to use event IDs. All 13 transformation tests passed.

**Streaming aggregation:** Live event freshness reached
3 seconds in one observation, but departure aggregations
showed approximately 10 minutes of lag. Watermark behaviour
is a possible explanation, not a confirmed root cause.

**Schema evolution:** The Databricks archive contained
21,920 records, including 883 version-2 records with
renamed fields. The strict Silver transformation excluded
those records. This demonstrated the need for explicit
schema compatibility and normalization.

**Machine learning:** On 2,602 historical OCEAN shipments,
adding carrier information improved test accuracy from
54.93% to 72.86%. The result is observational and cannot
be generalized directly to Helix Pharma AIR shipments.

**Continuous integration:** I deliberately introduced a
Terraform formatting error on a separate branch. CI failed,
then passed after correction. The pull request was merged
and the main-branch CI run verified green.

**Operational monitoring:** I published a synthetic message
with a temporary 180-second backlog threshold. An incident
and email appeared approximately 10 minutes after publication.
I removed the test message, verified recovery and restored
the 60-second threshold.

These experiments informed the proposed simpler production
architecture and highlighted the difference between
functional tests and sustained service-level guarantees.

## 4. Meeting the targets: freshness, reliability, budget

| Target | Observed result | Assessment |
|---|---|---|
| Freshness: 60 seconds | 3-second point observation | Sustained SLA unverified |
| Reliability: 99% per lane | 96.97%-97.67% | Not met |
| Budget: USD 60/month | Continuous coursework design exceeds nominal budget | Not demonstrated |

### Freshness

Session 7 measured the age of the latest BigQuery event
at 3 seconds. This is not a sustained end-to-end latency
distribution or a customer-specific percentile.

The configured monitoring policy alerts when the oldest
unacknowledged AIR Dataflow subscription message exceeds
60 seconds for 60 seconds. Monitoring delays mean that
this policy cannot guarantee detection before an SLA breach.

### Reliability

Session 10 reproduced the original historical results:

| Lane | On time / total | Reliability |
|---|---:|---:|
| ICN to FRA | 32/33 | 96.97% |
| SIN to LHR | 41/42 | 97.62% |
| HKG to LAX | 42/43 | 97.67% |

Overall, 115 of 118 shipments arrived within the
24-hour tolerance, giving 97.46% reliability.

The exact timestamp comparison confirmed the original
whole-hour calculation. All three lanes fail the target.

A separate streaming sample contained nine arrived
shipments, eight without recorded delay. Its 88.89%
indicator uses a different definition and cannot replace
the historical KPI.

The platform improves visibility into carrier delays,
but cannot itself guarantee physical carrier punctuality.

See [customer metrics](metrics.md).

### Budget

Historical gross cloud usage cost was EUR 49.19 from
16 November to 12 December, with EUR 9.02 remaining
after reported non-promotional savings and before
promotional credits.

Using historical effective unit rates and a 730-hour
monthly estimate, continuous Dataflow costs approximately
EUR 147.89 and GKE management approximately EUR 66.16.

Their combined illustrative gross cost is EUR 214.05
per month, excluding other platform costs.

The configured monthly budget is EUR 60 because the
billing account uses euros. This is not an exact
conversion of the customer's USD 60 target.

The first cost-reduction priority is to remove unnecessary
Kafka/GKE dependence and evaluate event-driven processing
instead of continuous Dataflow for the AIR path.

This sacrifices some unified streaming and replay
capabilities and requires new implementation and testing.
Production cost and sustained freshness remain unverified.

See [cost estimate](cost-estimate.md).

## 5. The redesign

Reserved for the Session 11 evolution brief.
