# High-Level Architecture

## Architectural position

Use a **modular control plane plus independently scalable execution workers**. For the prototype, modules share a repository and managed platform to reduce operational overhead. They communicate through versioned APIs and events so high-load or high-risk components can be separated without rewriting business logic.

A microservice per noun is rejected: it would add network, deployment, and data-consistency failure modes before team and load justify them. A single synchronous application is also rejected: connector bursts, durable approvals, model latency, and retries require asynchronous isolation.

## System context

```mermaid
flowchart LR
    U["Sales reps, AEs, managers, Sales Ops"] --> UX["Web workspace and embedded experiences"]
    A["Tenant administrators"] --> ADM["Admin and governance console"]
    SF["Salesforce"] <--> CG["Connector gateway"]
    M365["Outlook, Calendar, Teams"] <--> CG
    SL["Slack"] <--> CG
    SOC["Permitted social APIs"] <--> CG
    UX --> API["API and control plane"]
    ADM --> API
    CG --> EB["Event backbone"]
    API --> WF["Durable workflow engine"]
    EB --> WF
    WF --> AI["AI execution plane"]
    WF --> AP["Policy and approval service"]
    AI --> TG["Read-only tool and evidence gateway"]
    AP --> AG["Action gateway"]
    TG --> CG
    AG --> CG
    WF --> D["Operational data stores"]
    AI --> D
    API --> D
    D --> OBS["Audit, telemetry, evaluation, and analytics"]
```

## Major modules

| Module | Responsibility | Scale/isolation |
|---|---|---|
| Edge/API | Authentication, request validation, tenant resolution, UI APIs | Stateless horizontal |
| Tenant control plane | Policy, roles, mappings, templates, connector configuration | Strongly consistent |
| Connector gateway | OAuth/token mediation, provider adapters, rate limits, read/write separation | Partition by provider and tenant |
| Event ingress | Verify signatures, persist raw receipt, deduplicate, acknowledge quickly | Burst-scaled |
| Canonicalisation | Map provider objects/events to versioned domain records | Provider-specific workers |
| Workflow engine | Durable state, timers, retries, compensation, approval waits | Partitioned durable workers |
| Context/evidence service | Authorised retrieval, snapshots, evidence graph, redaction | Tenant/data-class isolated |
| AI execution plane | Agent DAG, model routing, schemas, guardrails, budgets | Queue and workload class |
| Policy decision point | Evaluate permissions, purpose, consent, action risk, retention | Low-latency and fail-closed |
| Approval service | Immutable proposal, reviewer authority, expiry, step-up auth | Strongly consistent |
| Action gateway | Idempotent writes, policy recheck, optimistic concurrency, verification | Provider-specific queues |
| Audit ledger | Tamper-evident security and decision events | Append-only |
| Evaluation service | Datasets, graders, regression gates, shadow/canary analysis | Offline/batch |
| Analytics | Product, quality, business, and cost measures | De-identified/aggregated |

## Deployment view

Recommended initial production platform:

- Azure UK South primary; UK West recovery where service support and contracts permit.
- Managed Kubernetes or equivalent managed container platform for stateless APIs and workers.
- Managed PostgreSQL for configuration, workflow metadata, approvals, and canonical projections.
- Managed event streaming for durable event transport; a schema registry controls compatibility.
- Managed Redis for short-lived cache, distributed rate buckets, and safe ephemeral coordination.
- Object storage for encrypted raw payload quarantine, evaluation artefacts, and permitted transcripts.
- Search/vector layer behind an internal retrieval interface; indexes are tenant-partitioned.
- Managed secrets/key vault; workload identity is preferred to long-lived credentials.
- Warehouse/lakehouse for authorised, minimised analytical data.

Product code depends on internal interfaces, not Azure SDKs, except inside infrastructure and provider adapters. This gives practical portability without pretending every cloud behaves identically.

## Data boundaries

### System of record

- Salesforce owns CRM business records.
- Microsoft 365 owns email, calendar, and Teams content.
- Slack owns Slack messages.
- Social providers own their permitted events/content.
- This product owns workflow state, proposals, approvals, policies, evidence references, evaluation artefacts, and audit.

### Storage classes

1. **Raw ingress quarantine:** encrypted, access restricted, very short retention.
2. **Canonical operational projection:** only fields needed for active workflows.
3. **Evidence snapshots:** immutable references and selectively captured excerpts/hashes required to explain a proposal.
4. **Vector/search index:** derived, tenant partitioned, deletable, never treated as source of truth.
5. **Audit metadata:** long-lived action/decision facts; content redacted or separately retained.
6. **Analytics:** pseudonymised or aggregated where possible.

## Multi-tenancy and scale

Every key, event, cache entry, log, trace, job, metric, and vector includes a non-user-supplied `tenant_id`. Tenant resolution occurs at the trusted edge and is propagated in signed workload context.

Initial pooled deployment:

- PostgreSQL row-level tenant enforcement plus application checks;
- tenant-prefixed object paths and cryptographic context;
- per-tenant event partitions or fair queues;
- per-tenant/provider/model quotas;
- workload concurrency pools by interactive, event, batch, and evaluation class;
- high-cardinality telemetry kept out of globally indexed metric labels.

Enterprise isolation tiers:

- pooled compute with logical data isolation;
- dedicated database/schema and encryption key;
- dedicated execution pool;
- fully dedicated regional deployment for regulated contracts.

Shard before a database or queue reaches sustained hot-spot limits. The shard directory maps tenant to cell. A **cell** contains workflow workers and tenant data dependencies; failure is contained to a bounded tenant set. Global control-plane data remains minimal.

## Consistency and transaction model

There is no distributed transaction across Salesforce, Microsoft, Slack, and this product. Use:

- transactional outbox for local database change plus event publication;
- inbox/deduplication table for received event IDs;
- idempotency key for each external effect;
- optimistic concurrency using provider versions/ETags where available;
- saga state for multi-system action packages;
- read-after-write verification;
- compensation only where semantically safe;
- reconciliation jobs to detect missing or divergent outcomes.

“Exactly once” is not promised. The product provides effectively-once business effects using at-least-once delivery, idempotency, and verification.

## Availability degradation

| Failure | Behaviour |
|---|---|
| AI provider unavailable | Preserve workflow; retry or allow manual completion; never lose source event |
| CRM unavailable | Queue approved actions, show status, respect approval expiry |
| Email unavailable | Do not mark sent; retry and verify using provider identifiers |
| Social API denied | Disable that trigger cleanly; other workflows continue |
| Retrieval incomplete | Lower evidence coverage and abstain where required |
| Policy service unavailable | Fail closed for data access and writes |
| Evaluation/analytics unavailable | Serving continues; release pipeline pauses if gates cannot run |
| Region unavailable | Invoke tested recovery; prevent double execution through fencing |

## Key architectural decisions still requiring validation

- transcript provider and participant-notice process;
- precise Azure services allowed by target customers;
- whether ZDR or customer-managed inference is contractually required;
- tenant-level storage of message bodies versus fetch-on-demand;
- recovery-region legal and service availability;
- social API access granted to the product;
- customer requirements for private networking and dedicated keys.

The previous diagram likely failed for three reasons:

1. The code fence used `mermaid id="..."` instead of exactly `mermaid`.
2. The diagram was too large for the embedded renderer.
3. It used nested subgraphs, HTML `<br/>` labels, and complex dotted-edge labels. Mermaid renderers can apply text-size limits and different HTML security settings. ([Mermaid][1])

Below are smaller diagrams using conservative Mermaid syntax.

## 1. Original high-level architecture

This is unchanged.

```mermaid
flowchart LR
    U["Sales reps, AEs, managers, Sales Ops"] --> UX["Web workspace and embedded experiences"]
    A["Tenant administrators"] --> ADM["Admin and governance console"]
    SF["Salesforce"] <--> CG["Connector gateway"]
    M365["Outlook, Calendar, Teams"] <--> CG
    SL["Slack"] <--> CG
    SOC["Permitted social APIs"] <--> CG
    UX --> API["API and control plane"]
    ADM --> API
    CG --> EB["Event backbone"]
    API --> WF["Durable workflow engine"]
    EB --> WF
    WF --> AI["AI execution plane"]
    WF --> AP["Policy and approval service"]
    AI --> TG["Read-only tool and evidence gateway"]
    AP --> AG["Action gateway"]
    TG --> CG
    AG --> CG
    WF --> D["Operational data stores"]
    AI --> D
    API --> D
    D --> OBS["Audit, telemetry, evaluation, and analytics"]
```

## 2. Where the agents live

Every catalogue agent runs inside the **AI execution plane**. The workflow engine controls which agent runs and in what order.

```mermaid
flowchart LR
    WF["Durable workflow engine"] --> AI["AI execution plane"]
    AI --> AGENTS["Specialist AI agents"]

    AGENTS --> TG["Read-only tool and evidence gateway"]
    TG --> CG["Connector gateway"]

    AGENTS --> D["Operational data stores"]
    AGENTS --> WF

    WF --> AP["Policy and approval service"]
    AP --> ACT["Action gateway"]
    ACT --> CG

    NOTE["Agents analyse and propose only"] --> AGENTS
    WRITE["Only Action Gateway performs external writes"] --> ACT
```

## 3. Intake and context agents

These agents prepare the event and collect the information required by the specialist agents.

```mermaid
flowchart TD
    EX["Example: meeting transcript becomes available"] --> EVENT["Sanitised event metadata and content"]

    EVENT --> IC["1. Intake classifier"]
    IC --> ICT["Tool: taxonomy lookup"]
    IC --> ICO["Output: workflow type, urgency and hazards"]

    ICO --> IR["2. Identity resolver"]
    PEOPLE["Participant identifiers and candidate records"] --> IR
    IR --> IRT["Tool: read-only identity search"]
    IR --> IRO["Output: resolved or ambiguous identities"]

    IRO --> CP["3. Context planner"]
    TASK["Workflow task and canonical references"] --> CP
    CP --> CPT["Tool: schema catalogue"]
    CP --> CPO["Output: typed retrieval plan"]

    CPO --> CA["4. Context assembler"]
    CA --> CAT["Tool: read-only evidence gateway"]
    CA --> CAO["Output: authorised evidence bundle"]

    CAO --> NEXT["Relevant specialist agent"]
```

### Example result

```text
Transcript received
    ↓
Classified as post-meeting follow-up
    ↓
Participants matched to CRM contacts
    ↓
Required CRM and meeting information identified
    ↓
Authorised evidence collected
```

## 4. Meeting, CRM and outreach agents

These agents run mainly during the post-meeting workflow.

```mermaid
flowchart TD
    BUNDLE["Authorised evidence bundle"] --> MA["5. Meeting analyst"]

    MA --> MAT["Tool: evidence lookup"]
    MA --> MAO["Output: facts, commitments, questions and objections"]

    MAO --> CRM["6. CRM mapper"]
    CRMINFO["CRM schema and current field values"] --> CRM
    CRM --> CRMT["Tool: read-only CRM metadata"]
    CRM --> CRMO["Output: proposed CRM field differences"]

    MAO --> OC["10. Outreach composer"]
    RULES["Approved facts, policy and template"] --> OC
    OC --> OCT["Tools: template read and evidence read"]
    OC --> OCO["Output: draft email or internal message"]

    MAO --> TP["Supporting component: task proposal builder"]
    TP --> TPO["Output: proposed tasks, owners and due dates"]

    CRMO --> EV["Evidence verifier"]
    OCO --> EV
    TPO --> EV
```

### Example

The customer says:

> We need a security review before signing.

The agents produce:

```text
Meeting analyst:
Customer requires a security review.

CRM mapper:
Propose Next Step = Schedule security review.

Outreach composer:
Draft an email confirming the security review.

Task proposal builder:
Propose a task for the sales representative.
```

None of these agents updates Salesforce or sends the email.

## 5. Lead, deal-health and social agents

These are alternative specialist branches. They do not necessarily run for the same workflow.

```mermaid
flowchart TD
    LEX["Example: website form requests contract automation"] --> LE["Lead evidence and transparent features"]
    LE --> LA["7. Lead analyst"]
    LA --> LAT["Tool: approved read-only sources"]
    LA --> LAO["Output: qualification, reasons and missing evidence"]

    DEX["Example: no customer interaction for 45 days"] --> FS["Feature snapshot and evidence"]
    FS --> DH["8. Deal-health analyst"]
    DH --> DHT["Tool: feature and evidence read"]
    DH --> DHO["Output: risk explanation and recommended actions"]

    SEX["Example: authorised company-page engagement"] --> SE["Permitted social event"]
    SE --> SS["9. Social-signal analyst"]
    SS --> SST["Tool: permitted read-only social source"]
    SS --> SSO["Output: classification and candidate account link"]

    LAO --> EV["Evidence verifier"]
    DHO --> EV
    SSO --> EV
```

## 6. Evidence, quality and action agents

These agents check the result and prepare the approval package.

```mermaid
flowchart TD
    PROPOSAL["Claims, drafts and proposed actions"] --> EV["11. Evidence verifier"]

    EV --> EVT["Tool: evidence read"]
    EV --> EVO["Output: supported, unsupported or contradicted"]

    EVO --> QC["12. Quality critic"]
    RUBRIC["Quality rubric"] --> QC
    QC --> QCO["Output: pass or enumerated defects"]

    QCO -->|One correction allowed| RV["Targeted revision"]
    RV --> EV

    QCO -->|Pass| ACT["13. Action planner"]
    ACT --> ACTT["Tool: capability catalogue"]
    ACT --> ACTO["Output: typed proposed-action package"]

    ACTO --> POLICY["Deterministic policy and approval service"]
    POLICY --> CODES["Policy decision codes"]

    CODES --> PE["14. Policy explainer"]
    PE --> PET["Tool: policy catalogue"]
    PE --> PEO["Output: user-readable explanation"]

    ACTO --> UI["Approval package"]
    POLICY --> UI
    UI --> AG["Action gateway after approval"]

    NOTE["Policy explainer cannot grant permission"] --> PE
```

## 7. Complete agent routing map

This final diagram shows how all the agents fit together without their detailed inputs and outputs.

```mermaid
flowchart TD
    WF["Durable workflow engine"] --> IC["Intake classifier"]
    IC --> IR["Identity resolver"]
    IR --> CP["Context planner"]
    CP --> CA["Context assembler"]

    CA --> MA["Meeting analyst"]
    CA --> LA["Lead analyst"]
    CA --> DH["Deal-health analyst"]
    CA --> SS["Social-signal analyst"]

    MA --> CRM["CRM mapper"]
    MA --> OC["Outreach composer"]
    DH --> OC

    MA --> EV["Evidence verifier"]
    CRM --> EV
    OC --> EV
    LA --> EV
    DH --> EV
    SS --> EV

    EV --> QC["Quality critic"]
    QC --> ACT["Action planner"]

    ACT --> POLICY["Policy and approval service"]
    POLICY --> PE["Policy explainer"]
    POLICY --> UI["Approval package"]

    UI --> AG["Action gateway"]
    AG --> VERIFY["Read-back verification"]
```

The key separation is:

```text
Workflow engine controls the process
AI agents analyse and propose
Policy service decides what is permitted
Human approves sensitive actions
Action gateway performs the external write
```

[1]: https://mermaid.js.org/?utm_source=chatgpt.com "Mermaid | Diagramming and charting tool"


