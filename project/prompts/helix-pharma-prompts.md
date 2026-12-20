# Selected AI learning and architecture prompts — Helix Pharma (SHP07)

**Student:** Varun Teja
**Module:** Cloud Computing and Data Architectures, SRH Hamburg
**Assessment:** December 2026

This is a curated record of AI-assisted learning and design discussions. The prompts are condensed, paraphrased or reconstructed from topics discussed across longer exchanges; they are not a verbatim transcript. Routine workshop commands and troubleshooting exchanges have been omitted. The notes summarise the concepts and their relevance to my coursework and proposed redesign.

## A. Understanding cloud computing concepts

### 1. Pub/Sub and decoupling
**Prompt:** Explain asynchronous messaging, buffering, resilience and fan-out using App Engine, Pub/Sub and Dataflow in my freight platform.

**Learning and application:** Pub/Sub allows producers and subscribers to operate independently. Subscription backlogs absorb temporary traffic spikes or processing interruptions, subject to retention and delivery settings. This helped me justify managed messaging for the AIR path and common ingestion in V2.

### 2. Kafka internals
**Prompt:** Explain Kafka brokers, partitions, replication, offsets, consumer groups and partition rebalancing using simple shipment event examples.

**Learning and application:** Brokers store and serve records, rather than performing application-level transformations. Partitions enable parallelism and ordering within a partition; consumer groups share partition assignments. I understood the control that Kafka offers, as well as the responsibility of running brokers on GKE.

### 3. Docker, Kubernetes and GKE
**Prompt:** Explain the relationship between Docker, Kubernetes, GKE and Kafka. What responsibilities does GKE manage compared with self-managed Kubernetes?

**Learning and application:** Containers package applications, Kubernetes orchestrates them, and GKE manages parts of the Kubernetes infrastructure. Kafka remains a workload with its own operational requirements. This distinction helped me reason about removing routine GKE-hosted Kafka from V2.

### 4. Event time and watermarks
**Prompt:** Explain event time, processing time, fixed windows, watermarks and allowed lateness using shipment events that arrive out of order.

**Learning and application:** A shipment event belongs to a window based on its event timestamp, not its arrival time. A watermark estimates event-time progress; allowed lateness determines how long late data can still update a window. This clarified why correct event-time handling matters to operational aggregates.

### 5. Lambda versus Kappa
**Prompt:** Explain how Lambda and Kappa handle historical reprocessing and streaming events. What happens when transformation logic needs correcting?

**Learning and application:** Separate live and batch paths can support different workloads, but their results must remain logically consistent. The Session 8 historical OCEAN experiment favoured batch rebuilding in that particular test; it did not establish that Lambda is universally faster or prove AIR freshness.

### 6. Cloud Storage versus BigQuery
**Prompt:** Discuss why raw events should be preserved separately from processed analytical data, particularly when processing logic contains errors.

**Learning and application:** Cloud Storage holds original event data for authorised replay and auditing, whilst BigQuery supports structured analytical queries. Keeping the original evidence allows erroneous transformations to be corrected without relying solely on derived tables.

### 7. Spark, Dataproc and BigQuery
**Prompt:** Explain distributed processing using Spark and Dataproc. When would BigQuery SQL be sufficient instead?

**Learning and application:** Spark distributes processing across workers, and Dataproc provides managed infrastructure for Spark workloads. Our relatively simple historical joins and aggregations can be expressed in SQL, so I proposed scheduled BigQuery processing instead of routinely running a separate Spark platform.

### 8. Databricks and Delta Lake
**Prompt:** Explain Bronze, Silver and Gold layers, schema evolution, time travel and MLflow using freight analytics examples.

**Learning and application:** Lakehouse layers organise raw, cleaned and curated data. Schema compatibility and version history matter when field definitions change or results require correction. The coursework experiments informed the design, but did not make Databricks a necessary V2 production dependency.

## B. Designing Helix Pharma V2

### 9. Understanding the evolution brief
**Prompt:** Review the Session 11 evolution brief and mock architecture board material. Explain the redesign requirements for Helix Pharma (SHP07) and how they affect my existing architecture.

**Design application:** I considered all eight requirements in the impact analysis, distinguished immediate work from deferred work, and identified conflicts requiring stakeholder agreement. This helped separate the implemented coursework from the proposed production platform.

### 10. Technology selection
**Prompt:** Evaluate Pub/Sub versus Kafka for a multi-tenant freight platform, considering infrastructure maintenance, scalability, operational complexity, replay capabilities and cost.

**Design application:** I proposed common Pub/Sub ingestion for AIR and OCEAN, retaining Dataflow for shared streaming processing. The trade-off is less direct control over Kafka-style partitioning and offset replay, which is balanced by archive-based recovery and reduced broker-management overhead.

### 11. Multi-tenancy and tenant isolation
**Prompt:** Evaluate how shared infrastructure can support 25 shippers while preventing cross-tenant data leakage and noisy neighbour problems.

**Design application:** Shared compute reduces duplicated fixed costs. Trusted tenant identity, separate datasets and archives, least-privilege IAM, per-tenant quotas and isolation tests address the risks introduced by sharing infrastructure. Separation and access controls still require validation.

### 12. Archive-first processing
**Prompt:** Explore how preserving original shipment events before downstream processing can improve replay, auditability and recovery after processing failures.

**Design application:** V2 saves the original event in a tenant-specific archive before publishing a processing message. Stable event IDs, idempotent writes and reconciliation are needed to handle failures between archival and publication. This introduces additional processing steps that must be tested against freshness targets.

### 13. High availability and disaster recovery
**Prompt:** Explain the difference between high availability and disaster recovery. Using a Frankfurt regional outage as an example, explain how the proposed architecture could meet a one-hour RPO and a two-hour RTO.

**Design application:** I proposed secondary-region recovery copies and deployable infrastructure rather than two continuously active systems. Restoration, replay, replication lag and regional failover need testing; the one-hour RPO and proposed two-hour RTO are objectives rather than measured capabilities.

### 14. Conflicting business requirements
**Prompt:** Explore how Helix's seven-year audit retention requirement conflicts with the platform's 30-day customer deletion requirement. What design decisions and stakeholder approvals would be necessary?

**Design application:** Ordinary customer records should be deleted within the required period, while only approved mandatory audit evidence is retained in a restricted archive. A retention exception must be agreed before applying irreversible retention controls.

### 15. Critical incident management
**Prompt:** Explain how Firestore, Cloud Tasks and Cloud Run could support immediate incident notification, human acknowledgement within ten minutes and escalation to backup responders.

**Design application:** Firestore would hold incident state, with Cloud Tasks scheduling an authenticated Cloud Run escalation handler. A named human must acknowledge the incident, not necessarily resolve a freight delay in ten minutes. A staffed on-call roster and independent fallback are necessary, and the proposed workflow remains untested.

### 16. Migration strategy
**Prompt:** Explore how to migrate from V1 to V2 without losing customer records, using historical backfill, parallel processing, reconciliation, gradual cutover and rollback.

**Design application:** I proposed a six-week migration in which V1 remains authoritative until V2 passes acceptance gates. Comparing event IDs, counts, checksums and rejected records is more reliable than comparing row counts alone. Tenant-by-tenant cutover and rollback reduce the risks of migration.

### 17. Financial justification
**Prompt:** Evaluate the financial benefits of sharing infrastructure across 25 shippers, distinguishing fixed costs, usage-dependent costs and the marginal cost of onboarding another customer.

**Design application:** The V2 model estimates USD 1,938 per month including contingency, or USD 77.52 per shipper against a USD 100 target. The marginal 26th shipper estimate is USD 41.28 where shared capacity is available. These are assumptions-based estimates, not actual production invoices.

## C. Architecture board preparation

### 18. Scaling beyond the original design
**Prompt:** If the platform were designed for 25 tenants but suddenly had 100, which components could become bottlenecks, and how should the architecture respond?

**Learning and application:** I would investigate Dataflow throughput, Pub/Sub backlog, BigQuery query demand, tenant quotas and recovery capacity. Four times the tenants potentially produce four times the workload, assuming comparable traffic per customer. Load testing is needed before identifying an actual bottleneck or approving expansion.

### 19. Architecture without budget constraints
**Prompt:** If budget were not a constraint, what changes would you make to the Helix Pharma architecture, and why? Which existing technology decisions would you retain?

**Learning and application:** An active-active regional design, dedicated capacity for demanding tenants and stronger incident response could improve resilience. More expensive infrastructure is not automatically better; I would retain suitable managed services unless an additional component solves a demonstrated requirement.

### 20. End-to-end architecture walkthrough
**Prompt:** Explain both V1 and V2 using the same pharmaceutical shipment example, describing the responsibilities of each component and the reasoning behind the redesign.

**Learning and application:** Following a departure event from carrier to customer made it easier to explain the purpose of each service. In V2, authentication, tenant-specific archival and shared stream processing change the way events are handled without changing the platform's core purpose. I distinguished implemented V1 experiments from the proposed V2 design throughout the presentation.

## Supporting project evidence

- [Project report](../../docs/project-report.md)
- [Implemented V1 architecture](../../docs/architecture/v1.md)
- [Proposed V2 architecture](../../docs/architecture/v2.md)
- [Architecture decision records](../../docs/adr/)
- [Reliability metrics](../../docs/metrics.md)
- [Cost estimate](../../docs/cost-estimate.md)
- [Evolution impact analysis](../../docs/redesign/impact.md)
- [Migration plan](../../docs/redesign/migration-plan.md)

The AI-assisted discussions were used to clarify concepts and examine alternatives. Experimental measurements are documented separately in the repository. The V2 design and associated costs remain subject to testing and approval; this prompt summary does not constitute evidence of a deployed production platform.
