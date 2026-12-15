# ADR 008: Secure customer API and market benchmarks

## Status

Proposed

Date: 2026-12-15

## Context

Shippers require programmatic access to shipment status
and carrier reliability metrics.

The company also requires daily market benchmarks
without exposing confidential customer information.

Direct customer access to shared analytical infrastructure
could introduce security, privacy and cost risks.

## Options considered

1. **Direct BigQuery access:** Simple integration but
   exposes analytical infrastructure and query costs.

2. **Dedicated API and analytics per tenant:** Stronger
   isolation but duplicated infrastructure and maintenance.

3. **Shared authenticated API with controlled benchmarks:**
   Centralized access controls and shared infrastructure
   with tenant-specific data access.

## Decision

Propose Option 3.

Use Cloud Run for an authenticated customer API.

Resolve tenant identity from verified credentials rather
than trusting customer-supplied tenant identifiers.

Enforce tenant-scoped authorization, request quotas,
bounded queries and precomputed analytical results.

Calculate daily carrier benchmarks using scheduled
BigQuery queries in a restricted internal dataset.

Publish only approved aggregates.

Initially suppress groups with fewer than five
contributing shippers. Apply minimum shipment counts,
contributor dominance checks and inference controls.

Do not expose individual customer contributions.

Introduce the external API in a later migration phase,
subject to customer agreement.

## Consequences

- **Cost:** Shared serving infrastructure limits
  duplication. API requests and analytical queries
  introduce variable costs.
- **Freshness:** Operational data targets 60 seconds,
  while market benchmarks refresh daily.
- **Complexity:** Requires authentication, authorization,
  rate limiting and privacy validation.
- **What gets harder:** Small-market benchmarks,
  overlapping releases and preventing inference attacks.

Benchmark suppression does not guarantee anonymity.

API performance, privacy controls and operating costs
require validation before production release.
