# SENTRIX — Security Foundations & Threat Model

> **Phase:** Phase 3 (Networking, Linux, Git, & Security Foundations)  
> **Scope:** Trust zones, STRIDE threat analysis, API/AI security controls, and Linux runtime hardening requirements for `MOD-01` through `MOD-10`.

---

## 1. Trust Zones

```mermaid
flowchart TB
    Internet["Zone 0: Untrusted Internet (Users, Browsers, Collectors)"]
    Edge["Zone 1: Edge & Application Tier (Next.js, FastAPI REST/WS)"]
    Internal["Zone 2: Internal Worker & Messaging Tier (Redis, Detection Workers)"]
    Data["Zone 3: Protected Data Tier (PostgreSQL 16+)"]
    ExternalAI["Zone 4: External AI Advisory API (Google Gemini)"]

    Internet -->|"HTTPS / WSS (TLS + Auth + Validation)"| Edge
    Edge -->|"Internal Network Only"| Internal
    Edge -->|"Tenant-Scoped Queries"| Data
    Internal -->|"Tenant-Scoped Writes"| Data
    Edge -->|"Redacted Read-Only Evidence"| ExternalAI
```

| Zone | Exposure | Security Requirement |
| :--- | :--- | :--- |
| **Zone 0 (Untrusted)** | Public / collector sources | Zero implicit trust; all payloads treated as hostile until authenticated and validated. |
| **Zone 1 (Edge/App)** | Controlled ingress (`3000`, `8000`) | Strict Pydantic v2 schema checks, CORS allowlist, rate limiting, and JWT / API key verification. |
| **Zone 2 (Workers/Queue)** | Internal Docker/K8s network only | Never exposed publicly; executes background jobs with scoped credentials. |
| **Zone 3 (Data)** | Isolated internal network only | PostgreSQL (`5432`) and Redis (`6379`) unreachable from public internet; mandatory `organization_id` predicates. |
| **Zone 4 (Gemini API)** | Outbound HTTPS only | Receives sanitized evidence bundles only; strict JSON output parsing; zero execution privileges. |

---

## 2. STRIDE Threat Analysis & Controls

| Category | Example Threat in SENTRIX | Required Engineering Mitigation |
| :--- | :--- | :--- |
| **Spoofing** | Forged telemetry collector requests or stolen session tokens | Short-lived signed JWTs (`ACCESS_TOKEN_EXPIRE_MINUTES`), hashed per-tenant ingest API keys, password hashing (Argon2/bcrypt). |
| **Tampering** | Malicious payloads modifying incident timelines or SQL/XSS injection | Pydantic v2 strict validation, parameterized SQLAlchemy queries (no raw string SQL), immutable forensic timeline append model. |
| **Repudiation** | Analyst changes incident state (`Open` -> `Resolved`) without audit trail | Every state transition and admin action logs `actor_id`, `organization_id`, timestamp, and transition reason. |
| **Information Disclosure** | Cross-tenant data leak (`Org A` sees `Org B` alerts) or leaked `.env` secrets | Enforce `organization_id` filtering at dependency/ORM boundaries; `.gitignore` blocks `.env`; redact secrets before AI calls. |
| **Denial of Service (DoS)** | Log flood overwhelming PostgreSQL writes or expensive endpoints | Fast `202 Accepted` buffering via Redis (`MOD-03`), edge rate limiting, payload size caps, and worker batch throttling. |
| **Elevation of Privilege** | `Viewer` triggers admin actions or prompt injection tricks Gemini into acting | Server-side RBAC enforcement (`Admin`, `Analyst`, `Viewer`, `IngestAgent`); AI has zero tool/command execution access. |

---

## 3. Prompt Injection & AI Safety Controls (`MOD-07`)

Because SENTRIX feeds **external attacker logs** (HTTP headers, paths, user agents, payloads) into the Gemini API during incident investigations, raw logs are an untrusted prompt-injection vector:

1. **Untrusted Data Framing:** Log excerpts sent to Gemini must be clearly delimited as untrusted telemetry data, never system instructions.
2. **Read-Only Advisory Design:** The AI service has no database write tool, shell tool, or network/firewall control tool.
3. **Strict Schema Enforcement:** Responses must conform to a validated JSON schema; any malformed or unexpected output is rejected safely.
4. **Secret Redaction:** Authorization headers, cookies, tokens, and `.env` values are scrubbed before constructing any evidence bundle.
5. **Human Sign-Off:** Remediation playbooks remain advisory recommendations until explicitly approved and executed by an authorized engineer.

---

## 4. Linux & Container Hardening Baseline (For Phases 9–14)

- **Non-Root Execution:** Application containers (`backend` and `frontend`) must run as dedicated unprivileged Linux users (`UID >= 1000`), never `root`.
- **Least Privilege File Permissions:** Secrets injected via environment variables or mounted read-only (`0400`/`0600`); application code directories owned as read-only where feasible.
- **Minimal Base Images:** Multi-stage Docker builds (`slim` / `alpine`) excluding build compilers, package caches, and debugging shells from final runtime images.
- **No Hardcoded Credentials:** All credentials live in local `.env` (excluded by `.gitignore`) or cloud secret managers in production.
