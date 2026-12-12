# ADR 002: Prefer Pub/Sub over Kafka for AIR ingestion

## Status
Accepted

Date: 2026-12-12

## Context

Helix Pharma (SHP07) requires AIR shipment updates within
60 seconds, 99% on-time arrivals per lane and a monthly
cloud budget of USD 60.

Session 5 demonstrated Kafka partition ordering,
replication, consumer groups, failover and replay.

Session 6 demonstrated AIR ingestion through App Engine,
Pub/Sub and BigQuery. The observed average event-to-publish
delay was approximately 97 milliseconds.

This was not an end-to-end ingestion latency measurement.

Session 10 estimated gross GKE management costs at
EUR 66.16 per month before worker nodes and savings.

## Options considered

1. **Kafka on GKE:** Persistent event log, partition-level
   ordering and direct control over consumer offsets.
   Requires broker, storage and Kubernetes operations.

2. **Google Cloud Pub/Sub:** Managed messaging with
   independent subscriptions, ordering keys and replay
   within configured retention limits.

## Decision

We chose **Pub/Sub for Helix Pharma AIR ingestion**,
because it avoids dedicated Kafka infrastructure and
reduces operational complexity.

Kafka remains part of the coursework OCEAN architecture.

The current combined Dataflow pipeline still depends on
Kafka. Removing that dependency requires implementation
changes to the proposed AIR-only production path.

## Consequences

- **Cost:** Pub/Sub showed negligible rounded historical
  charges. Production cost depends on traffic, delivery
  volume and retention. The USD 60 budget is not yet proven.
- **Freshness:** Low event-to-publish delay was observed.
  Sustained 60-second end-to-end freshness remains unverified.
- **Complexity:** Managed messaging reduces broker operations,
  but subscriptions, IAM, dead letters and monitoring remain.
- **What gets harder:** Kafka-style offset control and long
  historical replay require different mechanisms.
- **Reliability:** Business event IDs must be used for
  deduplication. Messaging cannot guarantee carrier punctuality.

Evidence: [Kafka](../kafka.md), [Pub/Sub](../pubsub.md),
[cost estimate](../cost-estimate.md).
