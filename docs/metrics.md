# Helix Pharma (SHP07) — Freight Reliability Metrics

## Launch customer

- Customer: Helix Pharma
- Shipper ID: SHP07
- Transport mode: Air freight
- Freshness target: 60 seconds
- Reliability target: 99% on-time arrivals on every lane
- Monthly cloud budget: $60

A shipment is considered on time if its actual arrival is
no more than 24 hours after its planned arrival.

## Delay per lane

| Lane | Trade lane | Shipments | Avg delay (hours) | On-time rate | Target | Status |
|---|---|---:|---:|---:|---:|---|
| ICN → FRA | Asia-Europe | 33 | 2.0 | 97.0% | 99% | FAIL |
| SIN → LHR | Asia-Europe | 42 | 1.3 | 97.6% | 99% | FAIL |
| HKG → LAX | Transpacific | 43 | 2.4 | 97.7% | 99% | FAIL |

Total shipments analyzed: 118
On-time shipments: 115
Overall on-time rate: 97.5% (rounded)

All three lanes fail the required 99% reliability target.

## Carrier-level reliability

| Lane | Carrier | Shipments | On-time rate | Late shipments |
|---|---|---:|---:|---:|
| HKG → LAX | AQL | 6 | 83.3% | 1 |
| HKG → LAX | FAL | 3 | 100.0% | 0 |
| HKG → LAX | MER | 20 | 100.0% | 0 |
| HKG → LAX | SKY | 14 | 100.0% | 0 |
| ICN → FRA | SKY | 7 | 85.7% | 1 |
| ICN → FRA | MER | 20 | 100.0% | 0 |
| ICN → FRA | FAL | 3 | 100.0% | 0 |
| ICN → FRA | AQL | 3 | 100.0% | 0 |
| SIN → LHR | AQL | 6 | 83.3% | 1 |
| SIN → LHR | FAL | 6 | 100.0% | 0 |
| SIN → LHR | MER | 20 | 100.0% | 0 |
| SIN → LHR | SKY | 10 | 100.0% | 0 |

## Key findings

1. All three lanes fall below the 99% reliability requirement.
2. Three of 118 shipments arrived more than 24 hours late.
3. AQL accounts for two late shipments.
4. SKY accounts for one late shipment.
5. MER and FAL have no late shipments in this sample.
6. Carrier sample sizes are limited; these results should not
   be interpreted as long-term carrier reliability guarantees.

## Architecture implications

- Operations data must be refreshed within 60 seconds.
- Carrier-specific delay monitoring is necessary.
- The platform should support alerts for delayed shipments.
- Historical analytics can be processed in batch where suitable.
- Cloud infrastructure must remain within $60 per month.
- Faster monitoring improves visibility but does not itself
  prevent carrier delays.

## Methodology

Source tables:
- freight.bookings
- freight.schedules

Bookings are joined to schedules using schedule_id.
Only bookings with matching schedule records are included.

Arrival delay is calculated using DATETIME_DIFF in hours.
On-time shipments have an arrival delay of at most 24 hours.

Metrics are based on the Session 3 workshop dataset.


---

## Session 10 — Reliability revalidation

Validation date: 2026-12-12

### Historical customer reliability

The original Session 3 delay_per_lane.sql query was
rerun against freight.bookings and freight.schedules.

The results exactly reproduce the original baseline.

| Lane | Shipments | On time | Reliability | Target | Status |
|---|---:|---:|---:|---:|---|
| ICN to FRA | 33 | 32 | 96.97% | 99% | FAIL |
| SIN to LHR | 42 | 41 | 97.62% | 99% | FAIL |
| HKG to LAX | 43 | 42 | 97.67% | 99% | FAIL |
| Overall | 118 | 115 | 97.46% | 99% | FAIL |

The overall rate is supplementary because the customer
requires 99% reliability on every individual lane.

### Data quality checks

- Joined records: 118.
- Distinct shipment IDs: 118.
- Duplicate joined shipment records: 0.
- Missing planned or actual arrival timestamps: 0.
- Booking period: 2026-10-01 to 2026-10-30.
- On-time shipments: 115.
- Late shipments: 3.

The original query uses DATETIME_DIFF in whole hours.

An additional exact timestamp comparison was performed
using actual_arrival <= planned_arrival plus 24 hours.

Both methods produced identical on-time counts on all
three lanes. Whole-hour granularity therefore did not
change classifications in this dataset.

Bookings without matching schedules remain excluded.

### Supplementary streaming assessment

Source: freight.live_events

Filters:

- shipper_id = SHP07
- mode = AIR

Observed event period (UTC):
2026-12-03 17:02:42 to 2026-12-03 17:05:39.

| Event type | Event records |
|---|---:|
| BOOKED | 16 |
| RECEIVED | 15 |
| DEPARTED | 11 |
| ARRIVED | 9 |
| DELIVERED | 4 |
| DELAYED | 1 |
| Total | 56 |

Shipment-level aggregation produced:

| Metric | Result |
|---|---:|
| Distinct shipments | 16 |
| Shipments with ARRIVED events | 9 |
| Shipments with DELAYED events | 1 |
| Arrived with recorded delay | 1 |
| Arrived without recorded delay | 8 |
| Delayed without ARRIVED event | 0 |
| Shipments with DELIVERED events | 4 |
| Maximum reported delay | 29 hours |

All nine ARRIVED events have NULL delay_hours values.
The DELAYED event reports a delay of 29 hours.

Using the Session 8 event-based methodology, the share
of arrived shipments without a recorded delay is:

8 / 9 = 88.89%.

This is a supplementary operational indicator, not
a replacement for the historical customer KPI.

### Interpretation and limitations

- Historical reliability remains 97.46%.
- All three historical lanes remain below 99%.
- The streaming sample contains only nine arrived
  shipments and covers a short observation period.
- Absence of a DELAYED event does not prove that a
  shipment arrived within its scheduled tolerance.
- Historical and streaming percentages measure
  different definitions and must not be combined.
- These are synthetic coursework datasets, not
  independently verified commercial shipment records.
- Revalidation confirms reproducibility, not an
  improvement in carrier performance over time.

### Operational implications

Retain the historical booking-based calculation as
the primary customer reliability KPI.

Use streaming events for operational visibility and
early identification of reported shipment delays.

Future production validation should include:

- Planned and actual arrival timestamps in live data.
- Consistent reliability definitions across pipelines.
- Larger samples and longer observation periods.
- Per-lane and per-carrier monitoring.
- Data completeness and duplicate-event checks.
- Sustained end-to-end freshness measurements.

The platform improves visibility into shipment delays,
but cannot itself guarantee physical carrier reliability.

### Query cost controls

The original historical query dry run estimated
126,212 bytes processed.

The streaming coverage query dry run estimated
2,023,781 bytes processed.

Executed analytical queries were limited to a maximum
of 50 MiB billed per query.

All queries were read-only.
No source tables were modified.
