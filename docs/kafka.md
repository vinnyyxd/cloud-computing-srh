# Session 5 — Kafka on GKE

## 1. Architecture

Deployed Apache Kafka using the Strimzi operator on a Google Kubernetes Engine (GKE) cluster named `freight`.

- Google Cloud project: `cc-varun-515116`
- Kafka cluster: `freight`
- Namespace: `kafka`
- Brokers: 3 (KRaft mode)
- Persistent storage: 10 GiB per broker, 30 GiB total
- Topic: `ocean-events`
- Partitions: 3
- Replication factor: 3
- Minimum in-sync replicas: 2
- Retention: 30 days

The `generator:v2` application publishes ocean shipment events into Kafka.

## 2. Topic Partitions and Replication

Initial topic inspection:

| Partition | Leader | Replicas | ISR |
|-----------|--------|----------|-----|
| 0 | 1 | 1,2,0 | 1,2,0 |
| 1 | 2 | 2,0,1 | 2,0,1 |
| 2 | 0 | 0,1,2 | 0,1,2 |

Each partition has three replicas, with leadership distributed across the brokers.

## 3. Shipment Ordering

Shipment ID: `LIVE-SHP01-66d28d-000046`

Route: Busan (KRPUS) to Long Beach (USLGB).

| Event | Partition | Offset |
|-------|-----------|--------|
| BOOKED | 2 | 2 |
| GATE_IN | 2 | 8 |
| LOADED | 2 | 28 |

All observed events for this shipment were stored in Partition 2 because the producer uses the shipment ID as the Kafka message key.

Kafka preserves event ordering within a partition. The offsets are not consecutive because other shipments also publish events into the same partition.

## 4. Consumer Groups and Lag

Created two independent consumer groups:

- `ops-dashboard`: consumed 50 messages
- `exec-report`: consumed 20 messages

Observed `ops-dashboard` offsets before replay:

| Partition | Current Offset | Log End Offset | Lag |
|-----------|----------------|----------------|-----|
| 0 | 0 | 268 | 268 |
| 1 | 0 | 332 | 332 |
| 2 | 50 | 274 | 224 |

Total consumer lag: 824 messages.

Consumer lag is calculated as:

Lag = Log End Offset - Current Offset

Each consumer group maintains independent offsets, allowing multiple applications to process the same topic without interfering with one another.

## 5. Broker Failure and Recovery

Simulated a broker failure:

```bash
kubectl -n kafka delete pod freight-dual-1
```

Topic description after broker deletion:

```text
Topic: ocean-events  PartitionCount: 3  ReplicationFactor: 3
Partition: 0  Leader: 2  Replicas: 1,2,0  Isr: 0,1,2
Partition: 1  Leader: 2  Replicas: 2,0,1  Isr: 0,1,2
Partition: 2  Leader: 0  Replicas: 0,1,2  Isr: 0,1,2
```

Partition 0 leadership changed from Broker 1 to Broker 2.

The producer continued successfully publishing events, with logs showing counts increasing from 600 to 780.

Strimzi recreated Broker 1 automatically, and all three brokers returned to Running and Ready.

This demonstrates Kafka's leader failover and replication-based fault tolerance. The observations confirm successful recovery, although they do not establish that no temporary interruption occurred.

## 6. Event Replay

Reset the `ops-dashboard` consumer group to the earliest available offsets:

```bash
kafka-consumer-groups.sh --bootstrap-server freight-kafka-bootstrap:9092 \
  --group ops-dashboard --topic ocean-events \
  --reset-offsets --to-earliest --execute
```

Result:

| Partition | Before | After |
|-----------|--------|-------|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 2 | 50 | 0 |

Verified that all three committed offsets were reset to zero.

Also executed a time-based reset:

```bash
kafka-consumer-groups.sh --bootstrap-server freight-kafka-bootstrap:9092 \
  --group ops-dashboard --topic ocean-events \
  --reset-offsets --by-duration PT10M --execute
```

Result: All three partitions received new offset 0.

Resetting consumer offsets changes the position from which the consumer group can replay retained events. It does not delete the Kafka event log.

## 7. Conclusion

This workshop demonstrated:

1. Deploying a persistent Kafka cluster on GKE using Strimzi.
2. Creating a replicated topic with three partitions.
3. Producing and consuming ocean shipment events.
4. Preserving shipment event ordering through key-based partitioning.
5. Monitoring independent consumer groups and consumer lag.
6. Recovering from a broker failure through leader failover.
7. Resetting consumer offsets to enable historical event replay.

The Kafka persistent volume claims were retained to support subsequent workshop sessions.
