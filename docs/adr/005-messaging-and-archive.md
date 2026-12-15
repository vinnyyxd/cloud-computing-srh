# ADR 005: Managed messaging and archive-first processing

## Status

Proposed

Date: 2026-12-15

## Context

The current platform uses Pub/Sub for AIR events and
Kafka on GKE for OCEAN events.

Supporting 25 shippers and four times today's event
volume requires scalable ingestion without duplicating
infrastructure or increasing operational overhead.

Helix also requires seven-year preservation of original
events and reproducible analytical reports.

## Options considered

1. **Retain Kafka and Pub/Sub:** Preserves existing
   integrations but requires maintaining two messaging
   platforms and Kafka infrastructure.

2. **Use Pub/Sub for both transport modes:** Reduces
   infrastructure management but requires migration
   and validation of ordering and replay semantics.

3. **Use Kafka for all events:** Provides configurable
   retention and offset-based replay but increases
   infrastructure and operational responsibilities.

## Decision

Propose Option 2 with an archive-first processing pattern.

An authenticated gateway publishes events to Pub/Sub.
An archive writer stores original events in tenant-specific
GCS buckets before publishing to an archived-events topic.

Acknowledge ingress messages only after successful
archival and downstream publication.

Dataflow consumes archived events for validation,
deduplication and analytical processing.

Use deterministic archive identifiers, retries,
dead-letter handling and reconciliation.

Replay historical events from GCS when necessary.

Migrate Kafka producers gradually and retain the existing
pipeline until reconciliation and rollback tests pass.

Use a Cloud Run archive writer with a Pub/Sub pull
subscription and tenant-specific batches of up to
ten seconds. Validate continuous execution costs,
acknowledgement deadlines and retry safety.

## Consequences

- **Cost:** Avoid routine Kafka and GKE infrastructure
  costs. Additional messaging, storage and archive
  processing charges must be estimated.
- **Freshness:** Archive-first processing introduces
  latency that must be tested against the 60-second target.
- **Complexity:** Managed messaging reduces broker
  administration but introduces archive reconciliation.
- **What gets harder:** Kafka offset-based replay,
  ordering compatibility and migration coordination.

This proposal does not guarantee exactly-once delivery.
Consumers must handle duplicate events safely.
