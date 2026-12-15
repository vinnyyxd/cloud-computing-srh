# ADR 006: Regional resilience and disaster recovery

## Status

Proposed

Date: 2026-12-15

## Context

The redesigned platform requires 99.5% monthly
availability and a regional recovery point objective
of at most one hour.

The current architecture includes a single-zone GKE
dependency and no tested cross-region recovery process.

The recovery strategy must also respect the average
budget of $100 per shipper per month.

## Options considered

1. **Single-region deployment:** Lowest cost but
   insufficient protection against regional disasters.

2. **Active-active multi-region deployment:** Faster
   failover but higher infrastructure costs and more
   complex consistency management.

3. **Pilot-light disaster recovery:** Regional managed
   services with secondary-region recovery data and
   infrastructure deployed or activated during recovery.

## Decision

Propose Option 3.

Retain Frankfurt as the primary region and select
an approved secondary region within the EU.

Use regional managed services to reduce dependence
on individual availability zones.

Maintain cross-region recovery copies of raw events,
BigQuery data, audit evidence, tenant configuration
and persistent incident state.

Monitor replication lag and alert before the
one-hour RPO is breached.

Use Terraform, restoration procedures and archive
replay to recover the platform.

Propose a two-hour RTO, subject to recovery testing.

Require tested ingestion failover, producer retries,
duplicate handling and reconciliation.

Propose cross-region GCS replication, BigQuery
dataset replication and periodic Firestore exports.
Validate recovery-copy age against the RPO.
Reconstruct pending escalation tasks after recovery.

## Consequences

- **Cost:** Avoid duplicating all continuously running
  compute. Replication, storage and recovery tests
  introduce additional charges.
- **Freshness:** Normal operation targets 60 seconds.
  Recovery may temporarily interrupt this target.
- **Complexity:** Requires replication monitoring,
  recovery automation and regular disaster exercises.
- **What gets harder:** Regional failover, data
  consistency and restoration of incident state.

The exact replication configuration and secondary
region require validation before implementation.

Availability, RPO and RTO remain unverified targets.
