# Session 6 — Air Events Through Pub/Sub

## Architecture

Air shipment events follow this pipeline:

Event Generator → App Engine Webhook → Pub/Sub air-events → BigQuery freight.air_events_raw

A separate debug subscription, air-events-debug, supports inspection and replay.

## App Engine Webhook

Project: cc-varun-515116

Region: europe-west3

Webhook URL: https://cc-varun-515116.ey.r.appspot.com/events

Health endpoint:
- GET / returned HTTP 200.
- Response: carrier webhook is up

Valid AIR event:
- POST /events returned HTTP 202.
- Pub/Sub message ID: 23619633838304021

Invalid OCEAN event:
- Response: {"error":"only AIR shipment events are accepted"}
- The webhook rejects non-AIR events with HTTP 400.

The webhook publishes messages using shipment_id as the ordering key.

## Pub/Sub and BigQuery

Terraform successfully created 16 resources with no modifications or deletions.

Pub/Sub topic: air-events

Debug subscription: air-events-debug

BigQuery table: freight.air_events_raw

The first generator run sent 200 AIR events at a configured rate of 2 events per second.

The BigQuery query returned:

| Event type | Count |
|---|---:|
| BOOKED | 62 |
| RECEIVED | 54 |
| DEPARTED | 36 |
| ARRIVED | 26 |
| DELIVERED | 20 |
| DELAYED | 3 |
| **Total** | **201** |

The total includes the earlier successful AIR test event.

## Event Processing Delay

For the 20 most recently published events:

- Minimum delay: 54 ms
- Average delay: approximately 97 ms
- Maximum delay: 132 ms

Delay was calculated as Pub/Sub publish_time minus the event_time field.

This measures event-to-publish delay, not complete end-to-end BigQuery ingestion latency.

## Duplicate Detection

A second generator run used:

- Mode: AIR
- Rate: 5 events per second
- Count: 200
- Duplicate setting: 0.1

The BigQuery query covering the previous 15 minutes returned:

| Metric | Count |
|---|---:|
| Messages | 281 |
| Distinct Pub/Sub message IDs | 281 |
| Distinct business event IDs | 263 |

Duplicate occurrences: 18

Duplicate occurrence rate: approximately 6.4% of messages in the query window.

All Pub/Sub message IDs were unique, but some business event IDs appeared more than once.

Therefore, downstream processing should use event_id for deduplication rather than relying on Pub/Sub message_id.

## Message Replay

The debug subscription was successfully instructed to seek to:

2026-12-02T17:43:53Z

Five AIR messages were subsequently retrieved and acknowledged successfully.

This confirms message availability after seeking, although the sampled message IDs were not compared with previously acknowledged IDs to conclusively demonstrate redelivery.

## Pub/Sub vs Kafka for Air Shipments

Pub/Sub is a suitable choice for the launch customer's AIR shipment events because it is fully managed and avoids operating Kafka brokers and Kubernetes workers.

For relatively modest event volumes, Pub/Sub can reduce operational effort and infrastructure-management costs, although actual costs depend on usage and retention.

Pub/Sub supports ordering keys for per-shipment ordering and subscription seek for replay within the configured retention window.

Kafka provides more direct control over partitions, consumer offsets, and retention, but requires additional operational effort when self-managed on GKE.

For this workshop, Pub/Sub is the preferred managed ingestion path for AIR events, while Kafka remains the self-managed path for OCEAN events.
