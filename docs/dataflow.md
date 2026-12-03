# Session 7 — Speed Layer on Dataflow

## Pipeline Architecture

The streaming pipeline uses Apache Beam on Google Cloud Dataflow to process freight shipment events from two sources:

- **OCEAN:** Kafka topic `ocean-events`, hosted on GKE.
- **AIR:** Google Cloud Pub/Sub subscription `air-events-dataflow`, receiving events through an App Engine webhook.

Both streams enter the same processing pipeline.

The pipeline performs three main operations:

1. **Raw archive:** Stores incoming event records in Google Cloud Storage (`gs://cc-varun-515116-raw/events/`) for auditing and reprocessing.
2. **Live events:** Parses and validates events, removes duplicates using `event_id`, and writes valid unique events to BigQuery `freight.live_events`. The `freight.live_status` view provides the latest shipment status.
3. **Departure aggregations:** Filters `DEPARTED` events, groups them by port in five-minute event-time windows, and writes the counts to BigQuery `freight.departures_by_port`.

## Customer Freshness Target

Launch customer: **Helix Pharma (SHP07)**

Freshness target: **60 seconds**

Measured freshness during the workshop: **3 seconds**, using the difference between BigQuery's current timestamp and the latest event timestamp in `freight.live_events`.

The measurement was within the target, but it represents a single point-in-time observation rather than a sustained end-to-end latency guarantee.

## Validation Results

- All 13 transformation unit tests passed.
- Local sample: 403 raw messages, 3 invalid messages, 17 duplicate occurrences, and 383 unique live events.
- Cloud BigQuery ingestion: 300 AIR events and 13,173 OCEAN events at the time of measurement.
- The `freight.live_status` view successfully returned delayed shipments.
- The `freight.departures_by_port` table contained 216 aggregation rows after the Dataflow job was drained.
- Cloud Storage archive files were created and sample JSONL records were inspected.

## Observation and Proposed Improvement

While Dataflow was running, departure events entered the aggregation branch, but no completed departure windows initially appeared in BigQuery. The aggregation branch showed approximately 10 minutes of data lag. After gracefully draining Dataflow, 216 window aggregation rows became available.

This is consistent with event-time watermark progression delaying window completion, although the exact cause was not conclusively established.

**Proposed improvement:** Investigate watermark progression across Kafka and Pub/Sub inputs and evaluate an appropriate early-trigger strategy so preliminary departure counts can become available before final window closure.

## Shutdown

The Dataflow streaming job `freight-live` was successfully drained, and the GKE node pool was scaled to zero. BigQuery tables and GCS archives were retained.
