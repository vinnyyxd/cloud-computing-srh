# ADR 007: Infrastructure management and deployment automation

## Status

Proposed

Date: 2026-12-15

## Context

The platform must support a growing team of five
engineers managing infrastructure for 25 shippers.

The current platform uses Terraform, GitHub Actions
and manual deployment procedures within one GCP project.

Concurrent infrastructure changes and unreviewed
production deployments introduce operational risks.

## Options considered

1. **Continue manual deployments:** Minimal initial
   effort but inconsistent execution and greater risk
   of conflicting infrastructure changes.

2. **Shared environment with automated deployments:**
   Improves consistency but does not adequately isolate
   development activities from production workloads.

3. **Separate environments with controlled CI/CD:**
   Provides isolation, reproducibility and reviewed
   infrastructure changes.

## Decision

Propose Option 3.

Use separate GCP projects for staging and production.

Store Terraform state in restricted GCS backend buckets
with versioning, state locking and separate environment
access controls.

Extend existing GitHub Actions workflows to include
automated tests, Terraform validation and deployment plans.

Require reviewed pull requests and production approval
before applying infrastructure changes.

Use Workload Identity Federation instead of persistent
service account keys for CI/CD authentication.

Apply least-privilege IAM and maintain operational
runbooks for deployment, rollback, incident response,
tenant onboarding and disaster recovery.

## Consequences

- **Cost:** Staging, state storage and deployment
  operations introduce additional expenses.
- **Freshness:** Safer releases reduce disruption risk
  but do not directly improve processing latency.
- **Complexity:** Requires environment management,
  deployment permissions and approval workflows.
- **What gets harder:** Coordinating schema changes,
  infrastructure rollback and emergency deployments.

Keep staging workloads smaller and temporary where
possible to control costs.

This is a proposed extension of the existing CI
implementation, not a deployed production pipeline.
