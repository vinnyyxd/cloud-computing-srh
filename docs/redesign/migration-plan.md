# Migration plan

From today's platform to the redesign, without losing data.

Status: Proposed, not executed.
Date: 2026-12-15.

## Migration objectives

Migrate the existing freight platform to the proposed
multi-tenant architecture while preserving historical
data, customer operations and rollback capability.

The migration must support:

- 25 isolated shippers and fourfold event volume.
- Helix Pharma's 60-second freshness target.
- 99.5% monthly platform availability.
- Regional recovery with an RPO of at most one hour.
- Seven-year pharmaceutical audit retention.
- Controlled tenant onboarding and deletion.
- A steady-state budget of USD 2,500/month.

The migration uses incremental deployment, historical
backfill, parallel processing and controlled cutover.

The proposed duration is six weeks, subject to
validation results and operational approval.

## Phases

| Phase | What changes | What keeps running meanwhile | How you know it worked | How you'd undo it |
|---|---|---|---|---|
| 1 - Foundation, week 1 | Establish separate staging and production environments, remote Terraform state, tenant registry, IAM, tenant datasets, archive buckets and recovery infrastructure. | All V1 ingestion, processing, storage and reporting. | Infrastructure validation, deployment tests, tenant isolation tests and recovery configuration checks pass. | Revert infrastructure changes through reviewed Terraform plans without modifying V1 resources. |
| 2 - Historical backfill, week 2 | Copy historical archives, migrate tenant-owned records and rebuild analytical tables. Preserve original event payloads and source references. | V1 remains authoritative for ingestion and customer reports. | Source and destination manifests, event identities, checksums and analytical totals reconcile. | Stop the backfill and rebuild incomplete V2 datasets from preserved source records. |
| 3 - Parallel processing, weeks 3-4 | Introduce Cloud Run ingestion, Pub/Sub for both modes, archive-first processing, V2 Dataflow, scheduled BigQuery SQL and Helix incident workflows. | V1 continues processing and remains the authoritative customer-facing system. | Event reconciliation, report parity, freshness, isolation, recovery, incident and cost tests pass. | Disable V2 shadow processing and retain V1 as the authoritative platform. |
| 4 - Controlled cutover, week 5 | Move selected tenants to V2 in small groups. Switch operational reporting only after each tenant passes its acceptance gates. | V1 remains available for rollback and processes mirrored events where required. | Each migrated tenant passes reconciliation, freshness, authorization and operational acceptance checks. | Restore V1 routing and reporting, then replay events received since the last reconciled checkpoint. |
| 5 - Retirement, week 6 | Retire unnecessary Kafka/GKE, legacy ingestion and routine Dataproc workloads after approval. Finalize runbooks and ownership. | V2 serves migrated tenants. Required legacy archives and recovery evidence remain protected. | All tenants accepted, no unexplained reconciliation differences, rollback tested and retirement approved. | Restore infrastructure from version-controlled configuration and replay preserved events where necessary. |

No phase advances solely because its scheduled date
has arrived. Acceptance gates must pass first.

## The data

### What moves, and how

#### Raw event archives

The existing GCS archive is the primary historical
source for migration and replay.

Create a source manifest containing:

- Object name and generation.
- Object size and checksum.
- Event count.
- Event-time range.
- Migration status.

Preserve original event payloads and source references.

Route records into tenant-specific archives using
validated shipper identities and the trusted registry.

Records with missing, ambiguous or inconsistent tenant
identity are quarantined for investigation rather than
assigned to an arbitrary tenant.

Do not rewrite or delete the original archive during
historical migration.

#### Kafka and Pub/Sub

Record Kafka partition offsets and establish migration
checkpoints before switching OCEAN ingestion.

Create dedicated migration subscriptions for AIR
traffic without disrupting existing consumers.

During parallel operation, use controlled mirroring
or replay to deliver equivalent source events to V2.

Use stable event identifiers across both architectures.

Acknowledge V2 ingress only after the required archive
write and downstream publication have succeeded.

Kafka offsets and Pub/Sub acknowledgement state are
not directly interchangeable. Reconcile using event
identities and source manifests.

Preserve Kafka data and existing subscriptions until
the migration and rollback gates have passed.

#### BigQuery

Migrate tenant-owned records into separate datasets.

Preserve or appropriately migrate:

- Bookings.
- Schedules.
- Carrier rates.
- Operational events.
- Shipment status.
- Historical reliability reports.

Shared reference data must be explicitly classified
and must not expose another tenant's private records.

Historical tables are rebuilt from validated source
records where possible.

Use partitioned and clustered tables to control
storage and analytical query costs.

Scheduled BigQuery SQL replaces routine Dataproc
processing only after equivalent results are verified.

#### Pharmaceutical audit evidence

Preserve Helix Pharma's original events, historical
report versions and correction history.

Retain available evidence linking reported figures
to their source records and calculation versions.

New corrections must record:

- Original and corrected values.
- Correction author.
- Correction timestamp.
- Reason for correction.
- Relevant source references.
- Calculation or report version.

Historical provenance that was never captured cannot
be reconstructed as verified evidence.

Any missing historical audit metadata must be
documented and reviewed with Helix Pharma.

#### Incident state

Migrate any existing open operational incidents,
including their creation times and known ownership.

Where the legacy system has only email notifications,
do not invent historical acknowledgement records.

The new incident workflow must persist incident state,
assign a named responder and support acknowledgement
and timed escalation.

Test escalation using synthetic incidents before
enabling production notifications.

### How you check nothing was lost

Use reconciliation at multiple levels rather than
relying on a single total row count.

| Validation | Acceptance condition |
|---|---|
| Raw archive integrity | Source manifests, checksums and original payloads reconcile. |
| Event identity | No unexplained missing tenant/event identity pairs. |
| Duplicate handling | Repeated delivery does not create duplicate business records. |
| Invalid records | Rejected and quarantined records are accounted for. |
| Tenant routing | Every accepted record belongs to the correct tenant. |
| Batch inputs | Booking, schedule and rate records reconcile. |
| Reliability reports | Equivalent definitions produce matching shipment totals and reliability figures. |
| Freshness | End-to-end event freshness meets the agreed 60-second target under representative load. |
| Tenant isolation | Cross-tenant access and unauthorized routing tests are rejected. |
| Regional recovery | Recovery exercise demonstrates an RPO of at most one hour. |
| Incident response | Named responder assignment, acknowledgement and escalation tests pass. |
| Audit retention | Required original records and report versions remain accessible and protected. |
| Cost | Measured pilot usage supports the steady-state budget assumptions. |

Historical event counts alone are insufficient because
raw archives may contain duplicates, invalid messages
and different schema versions.

Previous coursework identified differences between
raw records and validated analytical records.

The migration must explicitly account for these
differences rather than require raw and curated
row counts to be identical.

Use a reconciliation equation:

    Source records =
        accepted unique records
        + duplicate records
        + rejected or quarantined records

The categories must be mutually exclusive and
evaluated against the same source snapshot.

Compare event identity sets and payload integrity
in addition to aggregate counts.

### Cutover and rollback

Use tenant-level migration checkpoints.

Before each cutover:

1. Record the last reconciled source position.
2. Confirm that V2 has processed the required events.
3. Validate tenant-specific reports and permissions.
4. Confirm V1 rollback routing remains available.
5. Obtain operational approval.

During cutover, maintain controlled routing so that
customer-facing writes and reports have one
authoritative system.

Shadow processing must not trigger duplicate
customer notifications or duplicate external actions.

If a critical validation fails:

1. Stop further tenant cutovers.
2. Restore the previous authoritative routing.
3. Preserve events accepted during the failed cutover.
4. Replay missing events into the restored system.
5. Reconcile event identities and customer reports.
6. Investigate and correct the failure before retrying.

Rollback requires compatibility with the preserved
event schema and replay mechanisms.

Once legacy infrastructure has been retired,
rollback may require infrastructure restoration
rather than an immediate routing switch.

### What you delete, and when

Do not delete legacy data or infrastructure during
historical backfill or parallel processing.

Retirement requires:

- Completed event and report reconciliation.
- Successful tenant isolation tests.
- Verified recovery and rollback procedures.
- Approved retention and deletion policies.
- Operational sign-off.

After approval, retire unnecessary:

- Kafka brokers and associated GKE workers.
- Legacy ingestion services.
- Superseded Dataflow jobs and subscriptions.
- Routine Dataproc processing infrastructure.
- Temporary migration datasets and files.

Persistent disks, archives and recovery copies are
deleted only after their contents have been classified
and approved for removal.

Preserve historical coursework evidence and
version-controlled infrastructure definitions.

### Departing shipper data

The tenant offboarding workflow must:

1. Disable new ingestion and customer access.
2. Identify tenant-owned datasets, archives, reports,
   caches, credentials and recovery copies.
3. Export data where contractually required.
4. Delete ordinary tenant-owned data within the
   required 30-day period.
5. Verify deletion and retain an appropriate record
   of the completed offboarding process.

Backups and recovery copies must be included in the
deletion policy and restoration procedures.

A restored backup must not silently reintroduce
previously deleted tenant data.

Helix Pharma's seven-year audit retention requirement
conflicts with unconditional deletion within 30 days.

Obtain an approved contractual and legal exception
for mandatory pharmaceutical audit records.

Restrict retained evidence to authorized audit access
and remove ordinary operational copies where permitted.

Do not enable irreversible retention controls until
the applicable retention and deletion obligations
have been reviewed and approved.

## Cost while you migrate

### Steady-state baseline

The proposed V2 cost model estimates:

- USD 1,938/month for 25 shippers.
- USD 77.52 average monthly cost per shipper.
- USD 562/month headroom against the USD 2,500 budget.

See docs/cost-estimate.md for the detailed assumptions.

### Temporary V1 operating allowance

Historical billing provides the following quantified
monthly V1 infrastructure subtotal:

| Component | EUR/month |
|---|---:|
| Continuous Dataflow | 147.89 |
| GKE cluster management | 66.16 |
| Quantified subtotal | 214.05 |

At the planning exchange rate of EUR 1 = USD 1.20:

    EUR 214.05 * 1.20 = USD 256.86/month

This subtotal excludes Kafka worker compute, disks,
additional processing and other managed services.

Use a provisional total V1 operating allowance of
USD 600/month during migration.

The USD 600 figure is an engineering planning
allowance, not a measured production invoice.

### Parallel-running cost

Assume three weeks of full parallel operation:

- Weeks 3-4: shadow processing.
- Week 5: controlled cutover and rollback readiness.

For conservative planning, assume full V2 operating
cost during the overlap.

| Component | Monthly equivalent USD |
|---|---:|
| V2 including contingency | 1938 |
| Temporary V1 operating allowance | 600 |
| Additional migration and reconciliation allowance | 150 |
| Total during full overlap | 2688 |

The temporary monthly equivalent exceeds the
steady-state budget by USD 188.

This temporary exception requires explicit approval.

Three-week overlap using a 730-hour billing month:

    3 weeks * 7 days * 24 hours = 504 hours

    2688 * 504 / 730 = USD 1855.82

Additional overlap cost relative to V2 alone:

    (600 + 150) * 504 / 730
    = USD 517.81 approximately

### Six-week migration envelope

Use the following conservative phase allowances:

| Period | Duration | Monthly equivalent USD |
|---|---|---:|
| Foundation and historical backfill | 2 weeks | 2688 |
| Parallel processing and cutover | 3 weeks | 2688 |
| Retirement and stabilization | 1 week | 2688 |

The full monthly overlap allowance is deliberately
applied across all six weeks as a conservative
planning envelope.

    6 weeks * 7 days * 24 hours = 1008 hours

    2688 * 1008 / 730
    = USD 3711.65 approximately

This is a six-week infrastructure budget envelope,
not an expected single-month invoice.

Actual expenditure should be lower if V2 capacity
is introduced gradually and V1 is retired promptly.

The envelope excludes engineering salaries, human
on-call staffing, taxes and unpriced external services.

### Migration cost controls

- Start V2 with only the required pilot capacity.
- Use bounded historical backfill jobs.
- Monitor duplicate processing and storage costs.
- Keep parallel operation time-limited.
- Review actual expenditure before each phase.
- Extend overlap only with operational approval.
- Never delete required evidence merely to reduce cost.
- Stop unused compute after approved retirement.

If migration exceeds the planned duration, recalculate
the temporary budget before continuing.

## Operational acceptance and ownership

The proposed five-person engineering team should
assign responsibility for:

- Infrastructure and deployment.
- Ingestion and streaming processing.
- Data migration and analytical reconciliation.
- Security, tenant isolation and audit retention.
- Operational readiness and recovery.

These are responsibility areas, not necessarily
exclusive permanent job assignments.

Helix Pharma must separately approve a staffed
24/7 incident response roster with named responders
and backup escalation contacts.

Before final acceptance, verify:

- Deployment and rollback runbooks.
- Tenant onboarding and offboarding procedures.
- Regional recovery procedures.
- Incident acknowledgement and escalation.
- Cost monitoring and budget alerts.
- Ownership of unresolved operational risks.

## Outstanding decisions and risks

- Exact secondary-region configuration requires approval.
- Archive-first micro-batching requires implementation
  and freshness validation.
- Production Dataflow capacity requires load testing.
- Temporary migration costs remain provisional.
- Historical audit provenance may be incomplete.
- Pharmaceutical retention exceptions require approval.
- Benchmark privacy controls require adversarial testing.
- Customer API timing requires customer agreement.

The six-week schedule is a proposed planning assumption.

No production migration, resource deployment or
resource deletion has been performed as part of
this redesign exercise.

## Conclusion

The proposed migration preserves V1 as the
authoritative platform until V2 passes explicit
acceptance gates.

Historical backfill, parallel processing, event-level
reconciliation and tenant-by-tenant cutover reduce
the risk of data loss and service disruption.

Temporary dual-running costs are accepted only
within an approved migration budget.

Legacy infrastructure is retired only after
reconciliation, recovery, rollback and retention
requirements have been satisfied.
