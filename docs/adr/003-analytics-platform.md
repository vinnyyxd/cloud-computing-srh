# ADR 003: Prefer BigQuery for operational analytics

## Status
Accepted

Date: 2026-12-12

## Context

Helix Pharma (SHP07) requires operational AIR shipment
visibility within 60 seconds, 99% on-time arrivals per lane
and a monthly cloud budget of USD 60.

BigQuery already supports shipment analysis, live events,
latest shipment status and historical reliability tables.

Session 7 observed a 3-second latest-event freshness
measurement, although sustained latency was not verified.

Session 9 processed 21,920 archived records in Databricks,
demonstrating Delta Lake, schema evolution challenges,
time travel, restoration and MLflow experiments.

## Options considered

1. **BigQuery:** Managed analytical warehouse supporting
   SQL queries, streaming ingestion and operational reporting.

2. **Databricks:** Lakehouse platform supporting Spark,
   Delta Lake, historical processing and machine learning.

## Decision

We chose **BigQuery as the primary operational and
historical analytical platform for Helix Pharma**.

It integrates with the existing Google Cloud ingestion
pipeline and avoids introducing another required platform
into the live processing path.

Databricks remains useful for advanced historical
analysis, data engineering and machine learning experiments.

## Consequences

- **Cost:** BigQuery historical charges rounded to EUR 0.00
  in the billing report. Production query, storage and
  ingestion costs require workload estimates.
  Databricks Free Edition results do not establish
  commercial production pricing.
- **Freshness:** BigQuery demonstrated promising point-in-time
  freshness, but the 60-second SLA remains unverified.
- **Complexity:** Keeping operational analytics in GCP
  reduces cross-platform integration requirements.
- **What gets harder:** Advanced Spark workflows, Delta
  time travel and integrated ML experimentation require
  alternative tooling or a separate analytical environment.
- **Reliability:** Consistent schema validation and
  deduplication remain necessary across processing paths.

Evidence: [Dataflow](../dataflow.md),
[Databricks notebook](../freight-lakehouse.ipynb),
[Week 3 assessment](../week-3.md).
