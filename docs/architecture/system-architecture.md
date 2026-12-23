# SENTRIX — Phase 1: Requirements Analysis & System Architecture

> **Status:** Phase 1 Baseline Specification  
> **Platform:** SENTRIX — Intelligent Cybersecurity & Cloud Operations Platform  
> **Scope:** System requirements, architectural boundaries, core data flows, security guardrails, and conceptual domain model across `MOD-01` through `MOD-10`.

---

## 1. Purpose & Architectural Goals

SENTRIX unifies Security Operations (SecOps) and Site Reliability Engineering (SRE) within a single multi-tenant platform. Rather than treating infrastructure degradation and security events in separate tools, SENTRIX ingests telemetry into a shared pipeline, evaluates deterministic and statistical detections, manages auditable incident lifecycles, and assists analysts with read-only, evidence-grounded AI investigations.

### Primary Design Goals

1. **Tenant Isolation by Default:** Every organization boundary is enforced via explicit `organization_id` scoping across API dependencies, background workers, and ORM queries.
2. **Non-Blocking Ingestion:** Telemetry collectors must receive immediate acknowledgement (`202 Accepted`) backed by Redis buffering so burst traffic does not exhaust PostgreSQL connection pools.
3. **Deterministic + Statistical Detection:** High-signal rule signatures run alongside baseline anomaly checks with traceable alert provenance.
4. **Auditable Incident Workflows:** Every incident transitions through an explicit state machine with immutable forensic timeline entries and linked evidence artifacts.
5. **Constrained AI Copilot:** AI-assisted investigations use strict JSON output schemas grounded strictly in persisted evidence bundles and never perform autonomous destructive actions.

---

## 2. Requirements Matrix

### 2.1 Functional Requirements by Module

| Module | Component | Core Requirements |
| :--- | :--- | :--- |
| `MOD-01` | **Identity & Access Management** | Organization-scoped accounts, RBAC roles (`Admin`, `Analyst`, `Viewer`, `IngestAgent`), hashed credentials/API keys, and session lifecycle management. |
| `MOD-02` | **Infrastructure Asset Catalog** | Registry of hosts, services, containers, and network endpoints per tenant, including environment tags, criticality tiers, and service dependencies. |
| `MOD-03` | **Telemetry Ingestion Engine** | Schema-validated intake endpoints (Pydantic v2) for system metrics, HTTP access logs, and network flows; fast `202 Accepted` queuing into Redis. |
| `MOD-04` | **Network Traffic Intelligence** | Aggregation of source/destination IP flows, port/protocol distributions, and sliding-window request rate metrics per asset and tenant. |
| `MOD-05` | **Threat Detection Engine** | Evaluates deterministic signatures (e.g., brute-force login spikes, SQLi/XSS payload patterns) and statistical baseline deviations to emit structured alerts. |
| `MOD-06` | **Security Incident Management** | Incident lifecycle state machine (`Open` -> `Investigating` -> `Mitigated` -> `Resolved`), assignment, forensic timelines, and evidence lockers. |
| `MOD-07` | **Grounded AI Security Assistant** | On-demand incident analysis using the Google Gemini API; accepts read-only evidence bundles and returns structured hypotheses and human-approved remediation playbooks. |
| `MOD-08` | **Observability & Health Probing** | Service health/readiness endpoints (`/health`, `/ready`), Prometheus metrics export, Grafana dashboards, and structured JSON application logs. |
| `MOD-09` | **DevOps & Container Orchestration** | Multi-stage Docker builds for backend and frontend, local Docker Compose stack (PostgreSQL, Redis, Prometheus, Grafana), and Kubernetes readiness. |
| `MOD-10` | **IaC & CI/CD Automation** | Declarative Terraform cloud modules and GitHub Actions workflows for linting, type checking, unit/integration tests, and security scans. |

### 2.2 Non-Functional Requirements

| Category | Architectural Requirement |
| :--- | :--- |
| **Security & Isolation** | Enforce least privilege (PoLP), strict Pydantic ingress validation, tenant-scoped database queries, and zero raw secret storage in source control. |
| **Reliability & Backpressure** | Decouple HTTP ingress from database persistence via Redis queues; support worker retries and dead-letter handling for malformed or failed batches. |
| **Real-Time Responsiveness** | Broadcast newly created alerts and incident state transitions over tenant-scoped WebSocket channels (`ws`) without polling overhead. |
| **Maintainability** | Modular monolith backend (`api`, `core`, `models`, `schemas`, `services`, `workers`) within a unified monorepo for coordinated frontend/backend contracts. |
| **Observability** | Correlate requests, queued jobs, and detection runs using structured request/trace identifiers. |

---

## 3. High-Level System Architecture

```mermaid
flowchart LR
    subgraph Clients["External Clients & Telemetry Sources"]
        UI["Analysts & SREs (Browser)"]
        Agents["Host / Proxy / Network Collectors"]
    end

    subgraph Edge["Frontend & API Edge"]
        Next["Next.js Web Console (React 19 + TS)"]
        API["FastAPI Backend (REST + WebSockets)"]
    end

    subgraph Buffer["Messaging & Cache Layer"]
        RedisQ["Redis Ingestion Queue"]
        RedisPub["Redis Pub/Sub"]
    end

    subgraph Processing["Asynchronous Processing"]
        Workers["Ingestion & Detection Workers"]
        Rules["Deterministic + Statistical Rules"]
    end

    subgraph Storage["Persistence & Evidence"]
        PG["PostgreSQL 16+ (Tenant-Scoped Relational Store)"]
    end

    subgraph ExternalAI["AI Advisory Boundary"]
        Gemini["Google Gemini API (Read-Only Evidence -> JSON Playbook)"]
    end

    subgraph Monitoring["Observability Stack"]
        Prom["Prometheus Scraper"]
        Graf["Grafana Dashboards"]
    end

    UI <-->|"HTTPS / WSS"| Next
    UI <-->|"REST / WebSocket"| API
    Agents -->|"HTTPS Telemetry + API Key (202 Accepted)"| API

    API -->|"Enqueue Raw Events"| RedisQ
    API -->|"Read / Write Incidents & Assets"| PG
    API -->|"Read-Only Evidence Bundle"| Gemini
    Gemini -->|"Structured JSON Hypothesis"| API

    RedisQ -->|"Consume Batches"| Workers
    Workers -->|"Evaluate"| Rules
    Workers -->|"Persist Telemetry, Alerts, Incidents"| PG
    Workers -->|"Publish Alert / State Events"| RedisPub
    RedisPub -->|"Fan-Out Live Updates"| API

    API -->|"Expose /metrics"| Prom
    Prom -->|"Query Time-Series"| Graf
```

### Layer Responsibilities

- **Next.js Web Console (`frontend/`):** Renders the operational console, live alert stream, network intelligence views, and incident workbench using TypeScript and Tailwind CSS.
- **FastAPI Core (`backend/`):** Owns authentication/RBAC enforcement, Pydantic ingress validation, REST endpoints, WebSocket fan-out, and read-only AI orchestration.
- **Redis (`7+`):** Acts as both the asynchronous telemetry buffer between API ingress and background workers and the Pub/Sub bus for WebSocket updates.
- **PostgreSQL (`16+`):** Serves as the system of record for organizations, users, registered assets, normalized telemetry summaries, alerts, incidents, and forensic evidence.

---

## 4. Core Data & Control Flows

### 4.1 Asynchronous Telemetry Ingestion & Detection Flow

```mermaid
sequenceDiagram
    participant Collector as Telemetry Collector
    participant API as FastAPI Ingest Endpoint
    participant Redis as Redis Buffer & Pub/Sub
    participant Worker as Detection Worker
    participant DB as PostgreSQL
    participant WS as Analyst WebSocket Client

    Collector->>API: POST /telemetry (Tenant API Key + Payload)
    API->>API: Authenticate & Validate via Pydantic v2
    API->>Redis: XADD / RPUSH validated telemetry batch
    API-->>Collector: 202 Accepted (Batch ID)

    Worker->>Redis: Consume telemetry batch
    Worker->>DB: Persist normalized telemetry & update asset metrics
    Worker->>Worker: Run deterministic signatures & baseline checks
    alt Threat or Anomaly Detected
        Worker->>DB: Insert Alert & link/create Incident + Evidence
        Worker->>Redis: PUBLISH tenant alert event
        Redis-->>API: Deliver tenant event
        API-->>WS: Push live alert update
    end
```

### 4.2 Security Incident Lifecycle State Machine

Incidents in `MOD-06` follow a controlled state machine. Every transition requires an authenticated actor, timestamp, and reason recorded in the forensic timeline:

```mermaid
stateDiagram-v2
    [*] --> Open: Alert threshold or analyst creation
    Open --> Investigating: Analyst claims & starts triage
    Investigating --> Mitigated: Containment action verified by human
    Investigating --> Open: Reassigned or needs re-triage
    Mitigated --> Resolved: Root cause & recovery confirmed
    Mitigated --> Investigating: Regression or new indicators observed
    Resolved --> [*]
```

### 4.3 Grounded AI Security Assistant Boundary (`MOD-07`)

1. **Trigger:** An analyst explicitly requests AI triage on a specific incident (`organization_id`-verified).
2. **Context Assembly:** The backend constructs a bounded, read-only evidence bundle (incident metadata, linked alerts, relevant log excerpts, and affected asset context) with secrets/credentials redacted.
3. **Structured Inference:** The Gemini API responds strictly against a predefined JSON schema containing:
   - Summary of observed indicators
   - Evidence-backed attack/failure hypothesis with cited artifact IDs
   - Confidence level and explicit unknowns
   - Recommended containment/remediation steps
4. **Human Gate:** Recommendations are stored as advisory notes in the incident timeline. No remediation command or firewall/infrastructure change is ever executed automatically by the AI service.

---

## 5. Conceptual Domain Model (Baseline for Phase 6)

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : "employs"
    ORGANIZATION ||--o{ ASSET : "owns"
    ORGANIZATION ||--o{ INCIDENT : "tracks"
    ASSET ||--o{ TELEMETRY_EVENT : "emits"
    ASSET ||--o{ ALERT : "triggers"
    TELEMETRY_EVENT ||--o{ ALERT : "evidences"
    INCIDENT ||--o{ ALERT : "aggregates"
    INCIDENT ||--o{ EVIDENCE_ITEM : "contains"
    INCIDENT ||--o{ AI_INVESTIGATION : "assisted_by"
    USER ||--o{ INCIDENT : "assigned_to"

    ORGANIZATION {
        uuid id PK
        string name
        string slug
        datetime created_at
    }
    USER {
        uuid id PK
        uuid organization_id FK
        string email
        string role
    }
    ASSET {
        uuid id PK
        uuid organization_id FK
        string hostname
        string asset_type
        string ip_address
    }
    TELEMETRY_EVENT {
        uuid id PK
        uuid organization_id FK
        uuid asset_id FK
        string event_type
        jsonb payload
        datetime observed_at
    }
    ALERT {
        uuid id PK
        uuid organization_id FK
        uuid asset_id FK
        uuid incident_id FK
        string rule_id
        string severity
        datetime triggered_at
    }
    INCIDENT {
        uuid id PK
        uuid organization_id FK
        uuid assignee_id FK
        string status
        string severity
        string title
        datetime created_at
    }
    EVIDENCE_ITEM {
        uuid id PK
        uuid organization_id FK
        uuid incident_id FK
        string source_type
        jsonb artifact_snapshot
    }
    AI_INVESTIGATION {
        uuid id PK
        uuid organization_id FK
        uuid incident_id FK
        jsonb structured_output
        datetime created_at
    }
```

---

## 6. Security & Trust Boundaries

| Boundary | Control Mechanism |
| :--- | :--- |
| **External Ingress -> API** | TLS termination, strict Pydantic v2 validation, rate limiting, and authenticated JWT/API key verification. |
| **Collector -> Ingestion API** | Scoped ingest API keys bound to a single `organization_id` with minimal write-only telemetry permissions. |
| **Backend Services -> PostgreSQL** | Tenant-scoped session helpers/filters so queries never omit `organization_id` predicates. |
| **Backend -> Gemini API** | Read-only sanitized evidence payloads, strict JSON schema validation on responses, and mandatory human approval for remediation. |
| **Local / CI / Cloud** | Secret exclusion via `.gitignore` (Phase 2), environment-injected credentials, and automated dependency/SAST checks in CI (Phase 15). |

---

## 7. Next Phase Handoff

With Phase 1 requirements and architecture documented, **Phase 2 (Repository Structure & Environment Baseline)** will establish the monorepo directory skeleton (`backend/`, `frontend/`, `docker/`, `docs/`), root `.gitignore`, and environment configuration templates (`.env.example`) without mixing application implementation into the baseline commit.
