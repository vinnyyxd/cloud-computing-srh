# Helix Pharma — Freight Analytics Platform

SRH Hamburg | Cloud Computing and Data Architectures

## 1. Launch customer

Helix Pharma (SHP07) transports temperature-sensitive
pharmaceuticals by air.

| Requirement | Target |
|---|---|
| Transport mode | AIR |
| Operational freshness | 60 seconds |
| On-time reliability | 99% per lane |
| Original monthly cloud budget | USD 60 |
| Revised launch budget (Session 11) | USD 200 |

- GCP project: cc-varun-515116
- Region: europe-west3 (Frankfurt)
- Infrastructure as Code: Terraform
- Continuous integration: GitHub Actions

## 2. Implemented coursework architecture

The coursework platform processes AIR and OCEAN shipment
events. Helix Pharma primarily requires the AIR path.

```mermaid
flowchart TB
    AIR["AIR generator"] --> APP["App Engine webhook"]
    APP --> PUB["Pub/Sub air-events"]
    PUB --> RAW["BigQuery air_events_raw"]
    PUB --> SUB["air-events-dataflow"]
    PUB --> DEBUG["Debug subscription"]

    OCEAN["OCEAN generator"] --> KAFKA["Kafka on GKE"]
    KAFKA --> DF["Apache Beam / Dataflow"]
    SUB --> DF

    DF --> GCS["GCS raw archive"]
    DF --> LIVE["BigQuery live_events"]
    DF --> AGG["BigQuery departures_by_port"]
    LIVE --> STATUS["BigQuery live_status"]

    GCS --> SPARK["Dataproc Spark"]
    SPARK --> BATCH["BigQuery reliability batch"]
    KAFKA --> REPLAY["Dataflow replay"]
    REPLAY --> STREAM["BigQuery reliability stream"]

    GCS -.-> DELTA["Databricks Delta Lake"]
    DELTA --> ML["MLflow experiments"]

    SUB -.-> MON["Cloud Monitoring"]
    DF -.-> MON
    MON --> EMAIL["Email notifications"]
```

The individual components were tested during coursework.
Continuous operation of the complete platform is not
currently enabled.

The existing Dataflow launch script requires both Kafka
connectivity and the AIR Pub/Sub subscription.

## 3. Proposed production architecture

The selected customer-specific design is lightweight Lambda:

- Pub/Sub for managed AIR event ingestion.
- Cloud Run for event-driven validation and processing.
- BigQuery for operational and historical analytics.
- Cloud Storage for raw data and daily rate files.
- Scheduled processing for historical reporting.

See [Helix Pharma architecture](docs/architecture/helix-pharma.md).

Cloud Run is a proposed component, not a verified deployment.
The Session 10 inspection returned no Cloud Run services
in europe-west3.

The proposed architecture still requires workload, cost
and end-to-end freshness validation.

### Session 11: Multi-tenant production redesign

Status: Proposed, not deployed.

The evolution brief expands the platform to 25 shippers
and four times the current event volume.

| Requirement | V2 target |
|---|---|
| Shippers | 25 |
| Event volume | 4x current volume |
| Helix operational freshness | 60 seconds |
| Carrier reliability | 99% per lane |
| Monthly platform availability | 99.5% |
| Regional RPO | At most one hour |
| Proposed regional RTO | Two hours |
| Tenant data deletion | Within 30 days, subject to approved retention exceptions |
| Helix audit retention | Seven years |
| Incident acknowledgement | Within ten minutes, 24/7 |
| Average monthly budget | USD 100 per shipper |
| Total monthly budget | USD 2,500 |

V2 retains shared Pub/Sub, Dataflow, Cloud Storage
and BigQuery while introducing authenticated ingestion,
tenant isolation, archive-first processing, scheduled
SQL, secondary-region recovery and automated deployment.

Routine Kafka/GKE and Dataproc dependencies are removed
only after successful migration and validation.

The redesign also introduces controlled customer API
access, privacy-preserving benchmark publication and
Helix-specific audit and incident management.

#### Projected economics

| Metric | Estimate |
|---|---:|
| Monthly cost for 25 shippers | USD 1,938.00 |
| Average monthly cost per shipper | USD 77.52 |
| Monthly budget headroom | USD 562.00 |
| Marginal cost of shipper 26 | USD 41.28 |
| Three-week additional migration cost | USD 517.81 |

These are planning estimates, not measured production
costs. The marginal estimate assumes spare capacity.

The revised USD 200 launch budget does not change
historical Session 10 measurements or the configured
EUR 60 coursework budget alert.

The six-week migration uses historical backfill,
parallel processing, reconciliation, controlled
cutover and rollback gates to protect existing data.

See the [V2 architecture](docs/architecture/v2.md)
and [migration plan](docs/redesign/migration-plan.md).

Production deployment requires validation of costs,
freshness, availability, recovery, tenant isolation,
retention and incident acknowledgement.

## 4. Deployment from scratch

### Prerequisites

- Google Cloud project with billing enabled.
- Required IAM permissions and service APIs.
- Google Cloud CLI, Terraform, Python and Git.
- Docker and kubectl for Kubernetes experiments.
- Databricks Free Edition for lakehouse experiments.

Follow the [GCP setup guide](setup/gcp.md).

Configure the intended GCP project before deployment.
For each Terraform directory, configure the required local
variables, initialize, validate and review the plan before
applying it.

Never commit credentials, private tfvars, state files
or saved Terraform plans.

### Deployment order

| Order | Session | Deployment |
|---|---|---|
| 1 | Session 01 | Terraform: raw GCS bucket and IAM |
| 2 | Session 02 | Terraform: BigQuery dataset and tables; load.sh |
| 3 | Session 03 | Customer metrics and architecture decisions |
| 4 | Session 04 | Terraform: Artifact Registry, GKE and node pool |
| 5 | Session 05 | Strimzi operator and Kafka manifests |
| 6 | Session 06 | Terraform: Pub/Sub and IAM; App Engine webhook |
| 7 | Session 07 | Terraform: Dataflow support resources and outputs |
| 8 | Session 08 | Terraform: Dataproc support resources; batch and replay |
| 9 | Session 09 | Export data and execute Databricks notebook |
| 10 | Session 10 | Terraform: monitoring, dashboard and budget |

The detailed deployment commands are provided in the
corresponding session workshops linked below.

### Streaming dependencies

Before launching Session 7 Dataflow:

1. Create the raw archive bucket and freight dataset.
2. Deploy GKE and Kafka resources.
3. Deploy the AIR Pub/Sub topic and subscriptions.
4. Apply Session 7 Terraform.
5. Configure the Kafka VPC listener using
   starter/kafka/open-kafka-to-vpc.sh.
6. Activate the Python environment and install requirements.
7. From starter/pipeline, run run-on-dataflow.sh.

The launch script uses one e2-standard-2 worker and
writes to Cloud Storage and BigQuery.

Launching the pipeline starts billable compute.

### Batch and lakehouse experiments

Session 8 starter scripts:

- run-batch.sh
- run-replay.sh
- build-stream-table.sh

These compare historical OCEAN carrier reliability
using Lambda and Kappa processing.

Session 9 uses starter/export.sh to export the historical
archive and comparison tables into Databricks.

Databricks is an analytical experiment rather than a
required component of the Helix Pharma live path.

## 5. Manual deployment and configuration

Terraform manages the declared cloud infrastructure.
Additional operations outside Terraform include:

- Configuring project billing and local variables.
- Building and pushing generator container images.
- Applying Kubernetes application and Kafka manifests.
- Installing the Strimzi operator.
- Deploying the App Engine webhook.
- Launching Dataflow and Dataproc processing jobs.
- Creating the Databricks Volume and uploading data.
- Enabling GitHub Actions and repository access.

Refer to the corresponding workshops for detailed steps.

A complete independent inventory of manually created
console resources has not yet been established.

## 6. Continuous integration

The [CI workflow](.github/workflows/ci.yml) checks:

- Recursive Terraform formatting.
- Terraform initialization and validation.
- Event generator unit tests.
- Session 7 transformation unit tests.

Session 10 demonstrated a failing Terraform formatting
check on a pull request, followed by a successful fix
and merge into main.

The final main-branch CI run was verified green.

CI validates the code but does not deploy infrastructure.

## 7. Monitoring and operational readiness

Session 10 Terraform manages:

- Cloud Monitoring email notification channel.
- Pub/Sub backlog-age alert policy.
- Platform monitoring dashboard.
- Monthly cloud budget.
- Required monitoring and billing-budget APIs.

### Freshness alert

The alert condition monitors the oldest unacknowledged
message on air-events-dataflow.

- Threshold: 60 seconds.
- Condition duration: 60 seconds.
- Notification: email.

The dashboard displays undelivered messages, oldest
unacknowledged message age and Dataflow system lag.

A synthetic message was published with a temporary
180-second alert threshold.

An incident and email were observed approximately
10 minutes after publication.

The synthetic message was removed from the relevant
subscriptions and raw BigQuery table. Recovery was
verified and the 60-second threshold restored.

Metric ingestion and evaluation introduce additional
delay. This alert does not guarantee 60-second freshness.

### Budget monitoring

The configured budget is EUR 60 per month because the
billing account uses EUR. The customer target is USD 60.

Notifications:

- 50% actual spend.
- 90% actual spend.
- 100% forecast spend.

The budget sends notifications rather than imposing
a hard spending cap.

## 8. Customer performance

| Requirement | Observed result | Assessment |
|---|---|---|
| Freshness: 60 seconds | 3 seconds in Session 7 | Single observation; sustained SLA unverified |
| Reliability: 99% per lane | 96.97%, 97.62%, 97.67% | Revalidated in Session 10; all lanes fail |
| Budget: USD 60 | Dataflow estimated at EUR 147.89/month | Exceeds nominal EUR 60 budget |
| Monitoring | Incident, email and recovery verified | Functional |

The freshness observation measured the age of the latest
event in BigQuery, not a sustained end-to-end latency
distribution or a customer-specific latency percentile.

Departure aggregations showed approximately 10 minutes
of lag during the streaming experiment.

Shipment reliability measures physical carrier performance,
not cloud infrastructure availability.

See [metrics](docs/metrics.md) and
[cost estimate](docs/cost-estimate.md).

## 9. Teardown and cost control

After completing experiments:

1. Stop event generators and unnecessary producers.
2. Gracefully drain active Dataflow streaming jobs.
3. Delete temporary Dataproc compute clusters after jobs finish.
4. Scale the GKE node pool to zero using Session 4 configuration.
5. Verify that no unnecessary Compute Engine VMs remain.
6. Review App Engine versions and other deployed services.
7. Preserve required BigQuery tables, GCS archives and Kafka disks.
8. Retain Session 10 monitoring and budget resources.

Read-only verification commands:

```bash
gcloud dataflow jobs list --region=europe-west3 --status=active
gcloud dataproc clusters list --region=europe-west3
gcloud compute instances list
gcloud container clusters list
gcloud app versions list
gcloud run services list --region=europe-west3
```

An empty compute inventory does not guarantee zero cost.
GKE management, persistent disks, storage, networking
and managed-service charges may continue.

Do not destroy shared infrastructure or archived data
without reviewing the consequences.

## 10. Project documentation

- [Customer architecture](docs/architecture/helix-pharma.md)
- [Architecture decision records](docs/adr/)
- [Reliability metrics](docs/metrics.md)
- [Kubernetes](docs/kubernetes.md)
- [Kafka](docs/kafka.md)
- [Pub/Sub](docs/pubsub.md)
- [Dataflow](docs/dataflow.md)
- [Lambda versus Kappa](docs/lambda-vs-kappa.md)
- [Databricks notebook](docs/freight-lakehouse.ipynb)
- [Week 3 assessment](docs/week-3.md)
- [Production cost estimate](docs/cost-estimate.md)
- [Project report](docs/project-report.md)
- [Project report — PDF version](docs/Helix_Pharma_Project_Report.pdf)
- [Architecture board presentation](docs/Helix_Pharma_Architecture_Board.pptx)
- [AI learning and architecture prompts](project/prompts/helix-pharma-prompts.md)
- [Implemented V1 architecture](docs/architecture/v1.md)
- [Proposed V2 architecture](docs/architecture/v2.md)
- [Redesign impact analysis](docs/redesign/impact.md)
- [Migration plan](docs/redesign/migration-plan.md)

---

# Original course information

# Cloud Computing and Data Architectures — SRH Hamburg, Winter 2026

Over five weeks you build a freight-analytics data platform on Google Cloud, layer by layer, then redesign it and defend it at an architecture board.

Sessions run 16:30–19:00 in seminar room 1.4.

## Start here
1. Read the [course overview](COURSE_OVERVIEW.md)
2. [Set up Google Cloud](setup/gcp.md)
3. [Set up Databricks Free Edition](setup/databricks.md)
4. Fork this repo in session 3: your fork holds your own project, and it's what you hand in.

## Schedule
| # | Date | Session |
|---|---|---|
| 01 | 2026-11-16 | [Cloud architecture and GCP fundamentals](sessions/01-cloud-architecture-and-gcp-fundamentals) |
| 02 | 2026-11-18 | [Storing data in the cloud](sessions/02-storing-data-in-the-cloud) |
| 03 | 2026-11-20 | [Batch, streams and architecture patterns](sessions/03-batch-streams-and-architecture-patterns) |
| 04 | 2026-11-23 | [Docker and Kubernetes on GKE](sessions/04-docker-and-kubernetes-on-gke) |
| 05 | 2026-11-25 | [Kafka on GKE](sessions/05-kafka-on-gke) |
| 06 | 2026-11-30 | [Pub/Sub and App Engine](sessions/06-pub-sub-and-app-engine) |
| 07 | 2026-12-02 | [Dataflow](sessions/07-dataflow) |
| 08 | 2026-12-03 | [Spark on Dataproc](sessions/08-spark-on-dataproc) |
| 09 | 2026-12-04 | [Databricks](sessions/09-databricks) |
| 10 | 2026-12-09 | [Production readiness and project lab](sessions/10-production-readiness-and-project-lab) |
| 11 | 2026-12-10 | [Evolution brief](sessions/11-evolution-brief) |
| 12 | 2026-12-11 | [Redesign lab](sessions/12-redesign-lab) |
| 13 | 2026-12-14 | [Architecture board: shippers 1-3](sessions/13-architecture-board-shippers-1-3) |
| 14 | 2026-12-16 | [Architecture board: shippers 4-6](sessions/14-architecture-board-shippers-4-6) |
| 15 | 2026-12-18 | [Architecture board: shipper 7, then recap and AI foundations](sessions/15-recap-and-ai-foundations) |

## Repo layout
- `setup/` — account setup guides
- `sessions/` — one folder per session: slides, workshop, starter code, notes
- `project/` — brief, report template, marking criteria
- `architecture/` — reference architecture
- `event-generator/` — the shipment event generator used from session 2
