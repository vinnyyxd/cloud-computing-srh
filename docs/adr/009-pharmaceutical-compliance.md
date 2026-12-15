# ADR 009: Pharmaceutical auditability and incident escalation

## Status

Proposed

Date: 2026-12-15

## Context

Helix Pharma requires seven-year preservation of
original events and traceable historical report revisions.

Delayed temperature-controlled shipments require
human acknowledgement within ten minutes, 24/7.

The current platform has a raw archive and email
notifications but lacks these dedicated controls.

## Options considered

1. **Existing archive and email notifications:**
   Low additional cost but insufficient auditability
   and no verified human acknowledgement.

2. **Dedicated pharmaceutical platform:**
   Strong customization but duplicated infrastructure
   and higher operational costs.

3. **Shared platform with Helix-specific controls:**
   Retains shared infrastructure while adding dedicated
   audit retention and incident management.

## Decision

Propose Option 3.

Preserve original Helix events and versioned reports
in restricted audit storage for seven years.

Record correction author, timestamp, reason,
calculation version and supporting evidence.

Obtain approval for the retention exception to the
30-day tenant deletion requirement before enabling
irreversible retention controls.

Identify temperature-controlled shipments using
trusted shipment metadata.

Persist incident state, notify a named on-call
responder and record authenticated acknowledgement.

Use durable scheduled escalation to notify backup
responders before the ten-minute deadline.

Maintain a staffed 24/7 on-call roster and audit
the complete incident history.

Use Firestore for incident state and authenticated
acknowledgement. Cloud Tasks invokes a Cloud Run
escalation handler that checks incident state.
Reconcile missing tasks and make retries idempotent.

## Consequences

- **Cost:** Long-term storage, incident management
  and notifications increase operating expenses.
- **Freshness:** Incident detection depends on timely
  processing and accurate shipment metadata.
- **Complexity:** Requires retention governance,
  version tracking and escalation automation.
- **What gets harder:** Reconciling deletion with
  retention obligations and maintaining on-call cover.

Cloud infrastructure cannot guarantee human response.

Retention compliance and acknowledgement performance
require approval, implementation and testing.
