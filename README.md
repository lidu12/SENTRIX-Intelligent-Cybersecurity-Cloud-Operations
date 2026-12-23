# SENTRIX: Intelligent Cybersecurity & Cloud Operations Platform

> **SENTRIX** is an enterprise-grade cyber defense and infrastructure observability platform designed to unify Security Operations (SecOps) and Site Reliability Engineering (SRE). It ingests real-time system and network telemetry, evaluates deterministic and statistical threat signatures, manages incident lifecycles, and provides evidence-grounded AI investigations.

---

## 1. Executive Summary

Modern cloud-native environments operate at immense scale, generating gigabytes of telemetry per hour across distributed microservices, network proxies, and database clusters. Security analysts face crippling alert fatigue, while DevOps engineers struggle with context silos when infrastructure degradation is caused by malicious traffic.

**SENTRIX** bridges this gap by functioning as a unified intelligence engine:
- **Correlating** infrastructure metrics with security event streams.
- **Filtering** telemetry through high-throughput, deterministic detection pipelines.
- **Triaging** security incidents through an auditable, state-machine workflow.
- **Empowering** analysts with an AI-driven investigation copilot that derives hypotheses strictly from verified telemetry artifacts.

---

## 2. Core Functional Modules

The platform is structured into 10 decoupled functional modules:

| Module | Identifier | Purpose & Core Responsibility |
| :--- | :--- | :--- |
| **Identity & Access Management** | `MOD-01` | Multi-tenant organization boundaries, role-based access control (RBAC), and user session management. |
| **Infrastructure Asset Catalog** | `MOD-02` | Inventory of registered hosts, services, containers, and network endpoints with dependency tracking. |
| **Telemetry Ingestion Engine** | `MOD-03` | Validated, high-throughput intake of system metrics, HTTP access logs, and network flows via asynchronous queuing. |
| **Network Traffic Intelligence** | `MOD-04` | Analysis of IP flows, port distribution, protocol breakdown, and request rate anomalies. |
| **Threat Detection Engine** | `MOD-05` | Rule-based signatures (brute-force, injection patterns) combined with statistical baseline deviation checks. |
| **Security Incident Management** | `MOD-06` | Incident lifecycle state machine (`Open` $\to$ `Investigating` $\to$ `Mitigated` $\to$ `Resolved`), forensic timelines, and evidence lockers. |
| **Grounded AI Security Assistant** | `MOD-07` | Context-aware investigation copilot using the Gemini API to synthesize log evidence and formulate remediation playbooks. |
| **Observability & Health Probing** | `MOD-08` | Application performance monitoring (APM), Prometheus metric scrapers, and centralized structured logging. |
| **DevOps & Container Orchestration** | `MOD-09` | Docker multi-stage containerization, local Docker Compose staging, and Kubernetes deployment topology. |
| **Infrastructure as Code & CI/CD** | `MOD-10` | Declarative cloud provisioning (Terraform) and automated testing/security scanning pipelines (GitHub Actions). |

---

## 3. Technology Stack

| Layer | Technology | Engineering Rationale |
| :--- | :--- | :--- |
| **Frontend Framework** | **Next.js (React 19)** | Server-side rendering (SSR) for initial load speed; React Server Components for optimal data streaming. |
| **Frontend Language & Styling** | **TypeScript & Tailwind CSS** | Compile-time type safety; utility-first CSS for deterministic and maintainable design systems. |
| **Real-Time Client Sync** | **WebSockets (`ws`)** | Low-latency, full-duplex communication for live alert feeds and telemetry streaming. |
| **Backend Core** | **FastAPI (Python 3.13+)** | High-performance asynchronous execution loop (`asyncio`), native OpenAPI documentation, and dependency injection. |
| **Data Validation** | **Pydantic v2** | High-speed C-Rust powered schema validation for all ingress payloads and internal data contracts. |
| **Relational Database** | **PostgreSQL 16+** | ACID-compliant relational data modeling with robust foreign key constraints, indexes, and JSONB support. |
| **ORM & Migrations** | **SQLAlchemy 2.0 & Alembic** | Enterprise asynchronous Object-Relational Mapping with version-controlled schema migrations. |
| **In-Memory Cache & Broker** | **Redis 7+** | Sub-millisecond queueing for telemetry ingestion buffering, rate limiting, and real-time Pub/Sub distribution. |
| **AI Intelligence Engine** | **Google Gemini API** | Grounded large language model inference with strict JSON schema outputs and zero autonomous destructive capabilities. |
| **Observability** | **Prometheus & Grafana** | Industry-standard time-series metric collection and operational dashboards. |
| **Containerization** | **Docker & Docker Compose** | Reproducible development, testing, and production runtime environments. |

---

## 4. Architectural & Security Principles

1. **Defense-in-Depth:** Every internal boundary validates credentials and input payloads. Never trust client-supplied input.
2. **Asynchronous Ingestion Decoupling:** Ingestion endpoints accept telemetry immediately into a fast Redis queue buffer (`202 Accepted`) to prevent database write starvation during traffic spikes.
3. **Multi-Tenant Isolation:** All database queries for organization data must strictly enforce tenant scoping (`organization_id`) at the ORM layer to prevent cross-tenant data leakage.
4. **Deterministic AI Safety:** The AI assistant operates as an advisory tool only. It has read-only access to specific evidence bundles and requires human sign-off for any remediation actions.
5. **Least Privilege (PoLP):** Database users, service accounts, and application roles are granted only the minimum permissions necessary to perform their specific function.

---

## 5. Monorepo Repository Structure

The project is organized as a unified monorepo to maintain synchronized versioning between client and server:

```text
sentrix/
├── backend/                  # FastAPI Application Core
│   ├── app/
│   │   ├── api/              # REST & WebSocket route handlers
│   │   ├── core/             # Configuration, security, database session
│   │   ├── models/           # SQLAlchemy database models
│   │   ├── schemas/          # Pydantic validation schemas
│   │   ├── services/         # Business logic, detection rules, AI gateway
│   │   └── workers/          # Background queue processors
│   ├── alembic/              # Database migration scripts
│   └── tests/                # Unit and integration test suites
├── frontend/                 # Next.js Web Console
│   ├── src/
│   │   ├── app/              # App router pages and layouts
│   │   ├── components/       # Reusable UI component library
│   │   ├── hooks/            # Custom React hooks (WebSockets, data fetching)
│   │   ├── lib/              # API clients and utilities
│   │   └── types/            # TypeScript interface definitions
├── docker/                   # Container definitions & compose setups
│   ├── docker-compose.yml    # Development stack (PostgreSQL, Redis, Services)
│   ├── backend.Dockerfile    # Multi-stage build for FastAPI
│   └── frontend.Dockerfile   # Multi-stage build for Next.js
├── docs/                     # Architectural specs, RFCs, and guides
│   ├── architecture/         # System design diagrams and specs
│   └── security/             # Threat models and compliance documentation
├── .env.example              # Environment variable template (placeholders only)
├── .gitattributes            # Cross-platform line-ending normalization rules
├── .gitignore                # Global source control exclusion rules
└── README.md                 # Primary project manifest (this file)
```

---

## 6. Engineering Development Roadmap

Progress across the 17 core implementation phases:

- [x] **Phase 1: Requirements Analysis & System Architecture**
- [x] **Phase 2: Repository Structure & Environment Baseline**
- [x] **Phase 3: Networking, Linux, Git, & Security Foundations**
- [ ] **Phase 4: Frontend Foundations (Next.js, TypeScript, Tailwind)**
- [ ] **Phase 5: Backend Foundations (FastAPI, Async Python, Pydantic, REST)**
- [ ] **Phase 6: PostgreSQL & Database Architecture (SQLAlchemy, Alembic)**
- [ ] **Phase 7: Identity, Authentication & Multi-Tenant Organization Management**
- [ ] **Phase 8: Infrastructure Asset Management**
- [ ] **Phase 9: High-Throughput Telemetry Ingestion & Event Processing**
- [ ] **Phase 10: Network Intelligence & Threat Detection Engine**
- [ ] **Phase 11: Security Incident Management & Forensic Timelines**
- [ ] **Phase 12: Grounded AI Security Assistant (Gemini API Integration)**
- [ ] **Phase 13: Observability, Metrics & Health Probing (Prometheus)**
- [ ] **Phase 14: Containerization (Docker Compose Local Stack)**
- [ ] **Phase 15: CI/CD Pipeline Automation (GitHub Actions)**
- [ ] **Phase 16: Cloud Infrastructure as Code (Terraform & AWS/Kubernetes)**
- [ ] **Phase 17: Security Hardening, End-to-End Testing & Production Readiness**

