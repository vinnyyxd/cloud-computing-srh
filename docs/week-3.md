# Week 3 — Processing Architectures and Lakehouse

## 1. Lambda and Kappa architectures

Both processing approaches were implemented successfully.

The Lambda approach used Spark on Dataproc to calculate
carrier reliability from the historical GCS archive.
The Kappa approach replayed events through Kafka and
the streaming pipeline into BigQuery.

The batch calculation took approximately 3 minutes,
while the replay experiment took approximately 23 minutes
and 45 seconds. These timings describe our workshop
experiment and do not establish that Lambda is universally
faster than Kappa.

## 2. Reliability comparison and data quality

The batch table contained 19 carrier/date groups,
while the streaming and Databricks Gold tables contained
18 groups each.

All 18 common groups matched across all three metrics:
shipments arrived, shipments delayed and on-time share.

The batch-only NULL group contained 97 arrived shipments,
40 delayed shipments and an on-time share of 0.588.

Bronze preserved all 21,920 raw events. Investigation
identified two schema versions:

- Version 1: 21,037 records with unique event IDs.
- Version 2: 883 records with 842 unique event IDs.

Version 2 used carrier_code and occurred_at instead of
carrier and event_time. The existing Silver validation
excluded these records, leaving 21,037 unique events.

This explains the schema incompatibility and is consistent
with the missing group in the streaming and Gold results.
Agreement does not imply complete coverage of the raw data.

A production pipeline should normalize both schema versions,
validate timestamps, deduplicate events and quarantine
records that cannot be safely processed.

## 3. Delta Lake and time travel

Databricks implemented the Bronze, Silver and Gold layers,
separating raw ingestion, data cleaning and business metrics.

An intentional overwrite reduced Silver from 21,037 rows
and 10 carriers to 3,918 rows and one carrier.

Delta Lake history identified version 0 as the original
table and version 1 as the overwrite. Restoring version 0
created version 2 and recovered all 21,037 rows, 21,037
unique events and 10 carriers.

This demonstrated versioned storage, auditability and
recovery without reprocessing the original archive.

## 4. Machine learning and MLflow

The training dataset contained 2,602 completed ocean
shipments, with no missing values or duplicate shipment IDs.
Of these, 45.04% reported a delay.

Two logistic regression models were trained using the
same stratified 70/30 train-test split and random seed.

| Model | Test accuracy | Balanced accuracy |
|---|---:|---:|
| Always-on-time baseline | 54.9% | 50.0% |
| Lane only | 54.9% | 50.0% |
| Lane and carrier | 72.9% | 72.9% |

Adding carrier information improved test accuracy by
approximately 18 percentage points. Both runs were
successfully tracked and compared using MLflow.

The carrier-aware model could support operational risk
monitoring and help shippers compare candidate carriers
before booking. However, predictive associations do not
establish that changing carriers will cause fewer delays.

The experiment used ocean shipments, so its performance
cannot be directly generalized to air freight.

## 5. Recommendation for Helix Pharma

Helix Pharma requires air freight monitoring with
60-second data freshness, 99% reliability per lane
and a monthly budget of $60.

BigQuery and lightweight event processing remain the
preferred initial architecture because of their simpler
operational requirements and suitability for SQL analytics.

A lakehouse would become valuable if the customer needed
larger historical datasets, advanced machine learning,
schema evolution, reproducible transformations or
versioned data recovery.

The Databricks experiment demonstrates these capabilities,
but does not establish compliance with Helix Pharma's
freshness, reliability or budget targets.

For now, retain the lightweight architecture and introduce
lakehouse capabilities when justified by workload complexity,
data governance requirements and measured costs.
