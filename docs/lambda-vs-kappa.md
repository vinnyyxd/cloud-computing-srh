# Session 8: One Table, Two Ways

## Objective

Rebuild daily ocean carrier reliability using two processing
architectures and compare correctness, rebuild time, cost
and maintenance complexity.

## Architectures

### Lambda
GCS raw archive -> Dataproc Spark -> BigQuery batch table

Spark reads historical JSON events, filters OCEAN events
and executes reliability.sql.

Output: freight.carrier_reliability_batch

### Kappa
Kafka event log -> Dataflow replay -> BigQuery replay_events
-> reliability.sql -> BigQuery stream table

The existing Session 7 Beam pipeline is reused with a new
consumer group and earliest-offset replay.

Output: freight.carrier_reliability_stream

## Experimental Results

| Metric | Lambda | Kappa |
|---|---|---|
| Processing engine | Spark | Apache Beam / Dataflow |
| Historical source | GCS archive | Kafka |
| Compute worker | e2-standard-4 | e2-standard-2 |
| Additional Kafka node | Not required | e2-standard-4 |
| Batch execution | 3m 0.588s | N/A |
| Replay submission | N/A | 4m 43.919s |
| Replay start to drain request | N/A | 15m 8s |
| Replay including drain | N/A | Approximately 23m 39s |
| Final SQL table creation | Included in batch | 6.010s |
| Total measured rebuild time | 3m 0.588s | Approximately 23m 45s |
| Output rows | 19 | 18 |
| Recognized carrier/date groups | 18 | 18 |

Infrastructure provisioning, teardown and manual idle time
are excluded from the measured rebuild durations.

## Correctness

The replay produced 20,737 unique events with zero duplicate
event IDs. All three Kafka partitions reported zero lag.

The available Kafka offset range was 21,620 positions.
The difference of 883 was not independently classified.
Validation, deduplication and offset gaps are possible causes.

Both architectures produced identical results for all 18
recognized carrier/date combinations across six carriers
and three dates (2026-12-02 to 2026-12-04).

The verification compared shipments_arrived,
shipments_delayed and on_time_share.

Results:
- MATCH: 18
- BATCH_ONLY: 1
- STREAM_ONLY: 0
- MISMATCH: 0

The batch table contained an additional NULL carrier/date
group with 97 arrived shipments, 40 delayed shipments
and an on-time share of 0.588.

The streaming pipeline validates required fields and known
event types before processing. The Spark batch job reads
raw archived events without equivalent explicit validation.

These differences are plausible explanations for the extra
batch group, but its exact source was not independently
verified. Full table equivalence was therefore not achieved.

## Cost and Maintenance

Lambda completed the historical rebuild approximately
7.9 times faster in this experiment.

Lambda required a temporary Dataproc cluster. Kappa required
both a Kafka GKE node and a Dataflow worker during replay.

Kappa incurred additional startup, stateful processing
and graceful drain overhead.

Actual monetary billing was not measured, so an exact
cost comparison cannot be established.

Lambda maintains separate batch and streaming processing
paths. Kappa reuses the existing streaming pipeline for
historical replay, reducing duplicated processing logic.

Both rebuilds reuse the same reliability SQL.

Kappa depends on Kafka log retention, configured here
to 30 days. Lambda can rebuild from archived data
as long as that archive is retained.

## Recommendation

For this small historical rebuild, Lambda demonstrated
lower measured execution time.

Kappa offers a simpler unified processing model and
reuses existing streaming code, making it attractive
when replayable event logs are already maintained.

For Helix Pharma, the architecture should also satisfy
the 60-second live freshness requirement and the
99% reliability target.

This ocean reliability rebuild does not independently
validate those air-shipment service-level objectives.

Consistent schema validation and normalization should
be applied to both paths before claiming full equivalence.

## Infrastructure Cleanup

- Dataproc cluster deleted.
- Dataflow replay gracefully drained.
- GKE node pool scaled to zero.
- No active Compute Engine VMs.
- No active Dataflow jobs.
- No active Dataproc clusters.
- Kafka persistent disks and BigQuery results preserved.

Storage and applicable managed-service charges may continue.
