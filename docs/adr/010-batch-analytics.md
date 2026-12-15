# ADR 010: Scheduled SQL for routine batch analytics

## Status

Proposed

Date: 2026-12-15

## Context

The existing platform uses Dataproc Spark to rebuild
historical carrier reliability from archived events.

Session 8 demonstrated comparable results between
batch processing and streaming replay for recognized
carrier and lane groups.

Supporting 25 shippers within an average monthly
budget of USD 100 requires reducing unnecessary
infrastructure and operational complexity.

## Options considered

1. **Retain routine Dataproc processing:** Supports
   flexible transformations but requires additional
   compute, orchestration and operational management.

2. **Use scheduled BigQuery SQL:** Processes existing
   analytical datasets directly with consumption-based
   pricing and fewer infrastructure dependencies.

3. **Use streaming processing exclusively:** Reduces
   separate batch workflows but complicates historical
   corrections and periodic report reconstruction.

## Decision

Propose Option 2 for SQL-compatible batch workloads.

Preserve original bookings, schedules and carrier
rate files in tenant-specific GCS landing locations.

Validate schema and tenant identity using Cloud Run
before loading accepted records into BigQuery.

Use scheduled SQL for historical reliability reports
and daily analytical aggregation.

Apply partitioning, clustering, bounded queries and
idempotent report generation.

Validate equivalent report definitions and reconcile
results against the existing Dataproc implementation
before retiring routine Spark processing.

Retain Dataproc as an exceptional processing option
where SQL is insufficient.

Preserve Databricks experiments as coursework evidence,
not as a required production dependency.

## Consequences

- **Cost:** Avoid routine Spark cluster expenditure.
  BigQuery query consumption must be monitored.
- **Freshness:** Scheduled reports have explicit
  refresh intervals. Streaming operations remain
  separate and target 60-second freshness.
- **Complexity:** Fewer processing platforms and
  simpler analytical orchestration.
- **What gets harder:** Complex non-SQL transformations,
  historical corrections and large-scale query tuning.

Cost savings and report equivalence require validation
before production migration.
