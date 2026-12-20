# Project report: Helix Pharma
**Varun Teja | SHP07 | SRH Hamburg | December 2026**

Cloud Computing and Data Architectures — Google Cloud project `cc-varun-515116`

## 1. Architecture and rationale
Helix Pharma transports temperature-sensitive pharmaceuticals by air. The original targets were shipment visibility within 60 seconds, 99% on-time arrivals on every lane and a monthly cloud budget of USD 60. The platform can help identify delays and inform carrier decisions, but cannot physically accelerate freight.

**V1 – implemented coursework.** Imagine a shipment departs Seoul for Frankfurt at 10:00. The AIR generator simulates the carrier sending a departure event. An App Engine webhook receives and publishes it to Pub/Sub. Independent subscriptions support raw BigQuery ingestion, debugging and Dataflow; messages can wait while a subscriber is unavailable. OCEAN events use Kafka on GKE. Apache Beam defines validation, transformation and deduplication logic; Dataflow runs it. Processed events reach BigQuery's `live_status` view, whilst original events are archived in Cloud Storage. Dataproc Spark uses the archive to calculate historical reliability.

Terraform provisions the infrastructure, GitHub Actions checks code, and Cloud Monitoring observes backlog and lag. The coursework components were tested individually; the complete platform has not been validated in continuous production. Databricks was used separately for lakehouse and ML experiments.

My initial AIR-focused design proposed lightweight Lambda processing with event-driven Cloud Run. V2 instead retains shared Dataflow for the larger multi-tenant workload and uses scheduled SQL for historical analytics. Neither proposed production design has been deployed.

## 2. Service choices and trade-offs
**Pub/Sub rather than Kafka on GKE.** Kafka offers partition ordering, replication, consumer groups and offset-based replay, but requires broker, disk and cluster administration. Pub/Sub offers managed buffering, decoupling and independent subscriptions, with lower operational overhead. I sacrifice fine-grained partition and offset control. Session 6 measured approximately 97 ms from event to publish, excluding downstream processing.

**Lambda rather than Kappa.** Live status requires streaming, but historical reports can be rebuilt separately from raw data. In Session 8, a Spark batch rebuild took 3 minutes, compared with 23 minutes 45 seconds for Kafka replay through Dataflow (7.9 times faster in this experiment). All 18 recognised carrier/date groups matched; batch contained one additional NULL group. This was an OCEAN historical comparison, not evidence that Lambda universally improves live AIR freshness. Both paths must maintain consistent calculation logic.

**BigQuery rather than routine Spark or Databricks.** Our joins, filters and aggregations fit SQL, avoiding a dedicated analytics cluster. Databricks demonstrated Delta Lake, time travel, restoration and MLflow, but is unnecessary for the live path. The trade-off is reduced flexibility for complex distributed transformations and lakehouse-specific workflows.

Evidence: [V1 architecture](architecture/v1.md), [ADRs 001–003](adr/), [processing comparison](lambda-vs-kappa.md).
## 3. What I tried, what failed and what I changed
**Infrastructure:** I tested Kubernetes scaling, self-healing, rollouts and rollback, alongside Kafka failover and replay. These experiments showed the benefits of distributed infrastructure, but also its maintenance burden.

**Data correctness:** I corrected malformed-event handling, switched from processing time to event time, and deduplicated using event IDs rather than shipment IDs. All 13 transformation tests passed. A three-second event-age observation contrasted with approximately ten minutes of aggregation lag; watermark behaviour is a possible, unconfirmed explanation.

**Lakehouse and ML:** Of 21,920 archived records, 883 version-2 records with renamed fields were excluded by strict Silver logic. This highlighted the need for schema compatibility. On 2,602 historical OCEAN shipments, adding carrier information increased test accuracy from 54.93% to 72.86%; this does not establish predictive performance for Helix's AIR shipments.

**Production readiness:** CI rejected an intentional Terraform formatting error and passed after correction. In Session 10, a synthetic Pub/Sub backlog triggered an incident and email approximately ten minutes later using a temporary 180-second threshold. I removed the test message and raw test record, verified backlog recovery and restored the original 60-second threshold. This confirms infrastructure alerting, not the ten-minute human acknowledgement requirement.

## 4. Meeting the targets: freshness, reliability and budget
| Requirement | Evidence | Assessment |
|---|---|---|
| Freshness: 60 seconds | Latest BigQuery event age: 3 seconds | Single observation; sustained SLA unverified |
| Reliability: 99% per lane | 96.97%–97.67% | All three lanes missed target |
| Budget: USD 60/month | EUR 214.05 partial monthly estimate | Continuous affordability not demonstrated |

**Reliability.** The October historical synthetic bookings were revalidated in Session 10 using an exact 24-hour arrival tolerance.

| AIR lane | On time / total | On-time rate |
|---|---:|---:|
| ICN to FRA | 32/33 | 96.97% |
| SIN to LHR | 41/42 | 97.62% |
| HKG to LAX | 42/43 | 97.67% |
| Overall | 115/118 | 97.46% |

The overall rate does not replace the per-lane requirement. A separate streaming sample had eight of nine arrived shipments without a recorded delay (88.89%); the definition and coverage differ. Freshness must be measured over sustained traffic with event-to-visibility latency. A 60-second backlog alert with a 60-second condition duration cannot guarantee detection before a breach.

**Cost.** Gross historical spend (16 November–12 December) was EUR 49.19; EUR 9.02 remained after reported non-promotional savings, before promotional credits. At 730 hours/month, continuous Dataflow is estimated at EUR 147.89 and GKE management at EUR 66.16, totalling EUR 214.05 before other costs. The configured EUR 60 billing budget is not an exact USD conversion, and budget alerts do not cap spending. I would remove unnecessary Kafka/GKE dependencies first.

Evidence: [metrics](metrics.md), [Dataflow](dataflow.md), [cost estimate](cost-estimate.md), [lakehouse notebook](freight-lakehouse.ipynb).
## 5. The redesign
**Priorities.** The evolution brief requires 25 shippers within six months, four times the original event volume, and an average monthly budget of USD 100 per shipper (half Helix's revised USD 200 budget).

| Requirement | Priority and proposed response |
|---|---|
| Multi-tenancy | Now: shared infrastructure, separate data; 30-day offboarding deletion |
| Cost | Now: distribute shared processing costs; monitor usage by tenant |
| Availability | Now: 99.5% monthly availability; regional RPO at most one hour |
| Bigger team | Now: five engineers; staging, reviewed CI/CD and remote Terraform state |
| Customer API | Later, with agreement: authenticated tenant-scoped access and quotas |
| Market benchmark | Now: daily approved aggregates; suppress groups with fewer than five shippers |
| Helix audit | Now: seven-year original evidence and report history; agree deletion exception |
| Helix incidents | Now: named human acknowledgement within ten minutes |

### V2 architecture: one shared pipeline, isolated data
For the same departure event, a Cloud Run authentication gateway verifies the sender against a Firestore tenant registry. Both AIR and OCEAN events enter a common Pub/Sub ingress topic. A Cloud Run archive writer saves the original event to the correct tenant's Cloud Storage archive and only then publishes to an archived-events topic. Dataflow consumes that topic, validates schemas, transforms and deduplicates by stable tenant/event IDs, then writes to the tenant's BigQuery dataset. Operations views expose latest status; scheduled SQL builds historical reports.

Bookings, schedules and rate files arrive in tenant-specific GCS landing areas. Cloud Run validates ownership and schema before loading them directly into BigQuery. This batch path bypasses Dataflow. Raw files are retained for authorised replay and auditing.

**Retain:** Pub/Sub, Dataflow, Cloud Storage, BigQuery, Terraform and Monitoring. **Replace:** App Engine with Cloud Run, Kafka/GKE with common Pub/Sub ingestion, routine Dataproc Spark with scheduled SQL. **Add:** tenant registry, archive-first routing, isolated datasets and archives, incident management and regional recovery. Databricks remains an experiment.

### Sharing without leaking data
A customer could otherwise impersonate another shipper by manipulating a message's shipper ID. Trusted identities, least-privilege IAM, deny-access tests and separate datasets and archives reduce exposure. Per-tenant quotas, backlog monitoring and bounded autoscaling address the noisy neighbour problem; unusually demanding tenants can be isolated. Archive writes and processing publication need idempotent retries and reconciliation.

Daily market benchmarks use restricted cross-tenant processing. Suppressing groups below five contributing shippers, checking shipment counts and contributor dominance, and controlling overlapping releases reduces inference risk; these controls are not proof of anonymity.

Evidence: [V2 diagram](architecture/v2.md), [impact analysis](redesign/impact.md), [ADRs 004–010](adr/).
### Recovery and pharmaceutical compliance
High availability handles ordinary failures; disaster recovery restores service after a regional outage. At 99.5% monthly availability, a 30-day month allows 3 hours 36 minutes of downtime. I propose Frankfurt as primary, with recovery copies in an approved secondary EU region rather than two continuously active platforms.

The recovery point objective (RPO) limits acceptable data loss; the recovery time objective (RTO) limits recovery time. If Frankfurt fails at noon, the one-hour RPO requires data recoverable to at least 11:00, and the proposed two-hour RTO targets restoration by 14:00. Producers buffer and retry while traffic is redirected. Terraform recreates compute and messaging configuration; replicated GCS data, BigQuery replicas or restoration procedures, and frequent Firestore exports restore state. Outstanding Cloud Tasks are rebuilt from incident records. Replay missing events, deduplicate and reconcile before resuming service. Replication lag, routing and failover must be tested.

Helix's seven-year audit trail preserves original events, report versions, calculation provenance and who changed what, when and why. This conflicts with 30-day deletion. Ordinary customer data should be deleted on time, with only approved mandatory evidence retained separately under an agreed exception.

A critical delay triggers immediate notification to a named responder. Firestore records the incident and deadline; Cloud Tasks can invoke a Cloud Run escalation handler after five minutes (illustrative) if unacknowledged. At ten minutes, acknowledgement or breach is recorded. Acknowledgement is not resolution. A 24/7 on-call roster and independent fallback are essential because the two-hour regional RTO cannot satisfy this deadline.

### Estimated production economics
| Monthly model (25 shippers, USD) | Amount |
|---|---:|
| Base estimate | 1,615.00 |
| Including 20% contingency | 1,938.00 |
| Budget / headroom | 2,500.00 / 562.00 |
| Average per shipper / target | 77.52 / 100.00 |
| Marginal 26th shipper | 41.28 |

The 730-hour model assumes four times current traffic and spare capacity for shipper 26; it excludes staffing and tax. Prices, throughput and recovery capacity still require validation. Shared infrastructure reduces fixed costs per tenant, but storage and query usage rise with demand.

### Six-week migration and approval
**W1:** Foundations, IAM, staging and recovery. **W2:** Backfill the archive by verified tenant; quarantine ambiguous records and record IDs, counts and checksums. **W3–4:** Run V2 in shadow mode; V1 remains authoritative. Compare distinct event IDs, reports and rejected records, test freshness and isolation, and prevent duplicate incident alerts. **W5:** Cut over tenant by tenant, retaining routing rollback and replay. **W6:** Retire V1 only after acceptance and the rollback window.

Three weeks of dual running add USD 517.81 above the V2 baseline; the conservative six-week envelope is USD 3,711.65. This temporary expenditure requires approval.

**Recommendation.** Approve a controlled pilot and preparation for migration, not immediate production deployment. Test three principal risks: cross-tenant leakage, lost or duplicated events, and recovery or escalation breaches. V2 is a promising proposal; its SLA, isolation and cost targets have not yet been demonstrated.

Evidence: [recovery and compliance ADRs](adr/), [cost model](cost-estimate.md), [migration plan](redesign/migration-plan.md). Full repository: [vinnyyxd/cloud-computing-srh](https://github.com/vinnyyxd/cloud-computing-srh).
