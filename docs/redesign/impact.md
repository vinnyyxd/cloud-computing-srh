# Impact of the evolution brief

Launch customer: Helix Pharma (SHP07)

Status: Proposed redesign

## Customer targets

- Freshness: 60 seconds.
- Reliability: 99% on-time arrivals on every lane.
- Revised launch budget: $200/month (previously $60).
- Redesign budget: $100/month average per shipper.
- Total budget at 25 shippers: $2,500/month.
- Expected event volume: four times today's volume.
- Ops availability: 99.5% monthly.
- Regional disaster RPO: at most one hour.

## Requirement by requirement

| Requirement | What it touches in today's platform | Keep, change, add or remove | Priority |
|---|---|---|---|
| 1. From one shipper to 25 | Pub/Sub, Kafka, Dataflow, BigQuery, raw GCS archive | Keep shared ingestion and processing. Add trusted tenant identification, separate BigQuery datasets, tenant-specific archives, automated onboarding and deletion workflows. | Now |
| 2. Cost per shipper | GKE, Dataflow, Dataproc, BigQuery, GCS | Share processing costs, optimize queries and storage, and gradually replace Kafka on GKE with managed ingestion for both transport modes. Avoid routine Dataproc clusters where scheduled SQL is sufficient. | Now |
| 3. Staying up | Single-zone GKE, ingestion, Dataflow, BigQuery, archive, monitoring | Remove the single-zone dependency. Add regional resilience, cross-region recovery copies, replay procedures and recovery testing. Target RPO <= 1 hour and proposed RTO <= 2 hours. | Now |
| 4. A bigger team | Terraform, GitHub Actions, IAM, monitoring | Add separate staging and production environments, remote Terraform state, reviewed deployment pipelines, least-privilege access and operational runbooks. | Now |
| 5. An API for shippers | BigQuery live status and carrier reliability | Add an authenticated Cloud Run API with trusted tenant mapping, per-tenant rate limits, bounded queries and precomputed results. | Later: proposed month 3, subject to customer agreement |
| 6. A market benchmark | Bookings, schedules, carrier reliability tables | Add daily cross-tenant aggregation in a restricted internal dataset. Publish only approved aggregates with minimum contributor and shipment counts, dominance checks and inference controls. | Now |
| 7. Helix: seven-year auditability | Raw archive, event processing, BigQuery reports, corrections | Preserve original events and report versions for seven years. Record source references, calculation versions, correction author, timestamp and reason. Restrict changes and audit access. | Now |
| 8. Helix: human acknowledgement | Delay events, monitoring, notification channels | Add temperature-controlled shipment identification, persistent incident state, named on-call routing, acknowledgement tracking and timed escalation. | Now |

## Where the requirements pull against each other

### Deletion versus seven-year retention

A departing shipper's data must be deleted within 30 days,
but Helix requires seven-year audit evidence.

Push back on unconditional deletion of legally required
records. Obtain an approved retention policy and contractual
exception before enabling irreversible retention controls.

Delete ordinary operational copies where permitted and
restrict retained audit evidence to authorized purposes.
Without approval, the two requirements remain unresolved.

### Benchmark usefulness versus tenant privacy

Small groups can reveal another shipper's performance.

Initially suppress carrier-lane benchmarks with fewer than
five distinct contributing shippers. Also require sufficient
shipments, check contributor dominance and prevent inference
through overlapping or repeated releases.

Five contributors is a proposed threshold, not proof of
anonymity. Validate the release policy before publication.

### Availability versus cost

A fully active second production region would increase costs.

Prefer regional managed services and a recovery region with
replicated data and tested infrastructure deployment.
Validate recovery time and the one-hour data-loss limit
before claiming that the availability target is met.

### Auditability versus storage cost

Seven years of raw events and report versions increases
storage and recovery costs.

Keep frequently queried data in BigQuery and evaluate
compressed, lower-cost archival storage for older evidence.
Include retrieval and recovery costs in the estimate.

## Assumptions and questions for the company

- Growth to 25 shippers is gradual over six months.
- Fourfold event volume is a planning estimate, not a
  measured production throughput.
- New shippers may use air or ocean freight.
- Carriers can use managed ingestion directly or through
  a compatible adapter; migration requires verification.
- Every event can be assigned a trusted tenant identity.
- Temperature-controlled shipment metadata and delay
  detection rules will be supplied by Helix.
- Helix supplies a staffed 24/7 on-call roster and backup
  contacts. Software cannot guarantee human response alone.
- The company approves the retention/deletion exception
  and defines which records must be retained.
- The secondary recovery region and data residency
  requirements must be approved.
- API delivery in month 3 requires customer agreement.
- Cloud resource costs are within scope; staffing costs
  are excluded from the cloud budget and tracked separately.
- Costs, isolation, freshness, privacy and recovery targets
  must be validated before production acceptance.

## Scope and priorities

The redesign retains the existing managed messaging,
stream processing, analytical storage and infrastructure
automation backbone where appropriate.

Immediate priorities are tenant isolation, availability,
cost control, auditability, escalation and safe benchmarks.

Defer the external API until the core platform is stable,
subject to contractual agreement. Push back on unconditional
deletion of mandatory audit records and unsafe benchmarks.

This is a design proposal, not a deployed or tested platform.
