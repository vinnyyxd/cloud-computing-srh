# ADR 004: Shared processing with tenant-isolated storage

## Status

Proposed

Date: 2026-12-15

## Context

The platform must grow from one launch customer to 25
shippers while handling four times today's event volume.

Helix Pharma requires 60-second freshness, 99% carrier
reliability per lane and seven-year auditability.

The redesign budget is $100 per shipper per month on
average, or $2,500/month for 25 shippers.

The current platform uses shared analytical tables and
a shared raw archive without enforced tenant isolation.

## Options considered

1. **Dedicated infrastructure per shipper:** Separate
   messaging, processing and storage. Strong isolation
   but duplicated fixed costs and operational overhead.

2. **Fully shared infrastructure:** Shared processing
   and tables with row-level access policies. Economical
   but more difficult tenant-specific retention and deletion.

3. **Shared processing with isolated storage:** Shared
   Pub/Sub and Dataflow, with separate BigQuery datasets
   and GCS archive buckets for each tenant.

## Decision

We propose Option 3 because it balances infrastructure
cost, tenant isolation and operational complexity.

Authenticate event sources and resolve tenant identity
before ingestion. Validate routing, use tenant-scoped
access controls and automate onboarding through Terraform.

Use tenant-specific retention policies, subject to approval
of Helix's audit retention exception.

Use Firestore for the trusted tenant registry.
Provision tenant resources through reviewed Terraform.
Verify offboarding and deletion within 30 days,
subject to approved audit retention exceptions.

## Consequences

- **Cost:** Shared compute avoids duplicating continuous
  processing infrastructure 25 times. Exact costs will
  be quantified in the redesign cost estimate.
- **Freshness:** Shared streaming processing targets
  60 seconds. Tenant routing and contention require testing.
- **Complexity:** Automated provisioning, tenant routing,
  access policies and isolation tests become necessary.
- **What gets harder:** Cross-tenant analytics, noisy
  neighbour management and coordinated schema changes.

Separate storage reduces exposure but does not eliminate
cross-tenant leakage risks from shared processing.
