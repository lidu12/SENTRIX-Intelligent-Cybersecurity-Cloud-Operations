# SENTRIX — Networking, Linux & Git Operational Baseline

> **Phase:** Phase 3 (Networking, Linux, Git, & Security Foundations)  
> **Scope:** Port architecture, network segmentation, Linux process/service conventions, and Git repository discipline.

---

## 1. Service Port & Protocol Map

| Service | Container / Process | Internal Port | Exposure Policy | Protocol |
| :--- | :--- | :--- | :--- | :--- |
| **Web Console** | `frontend` (Next.js) | `3000` | Public / Reverse Proxy Edge | HTTP / HTTPS |
| **Backend API & WS** | `backend` (FastAPI) | `8000` | Public Edge (via Proxy in Prod) | HTTP / WebSocket (`ws`/`wss`) |
| **PostgreSQL** | `postgres` (`16+`) | `5432` | Internal Network Only | TCP |
| **Redis** | `redis` (`7+`) | `6379` | Internal Network Only | TCP |
| **Prometheus** | `prometheus` | `9090` | Internal / Admin VPN Only | HTTP |
| **Grafana** | `grafana` | `3001` | Internal / Admin Auth Only | HTTP / HTTPS |

### Key Networking Rules

1. **No Public Database or Broker Ports in Production:** PostgreSQL (`5432`) and Redis (`6379`) bind only to private container/VPC networks.
2. **Strict CORS Policy:** FastAPI `CORS_ORIGINS` allows only explicit frontend origins (e.g., `http://localhost:3000` in dev; verified HTTPS domain in prod)—never `*` with credentials.
3. **Health & Readiness Separation:** Services expose lightweight liveness (`/health`) and dependency-verified readiness (`/ready`) endpoints for container orchestrators and load balancers.

---

## 2. Linux Operations Baseline

| Area | Standard Practice for SENTRIX |
| :--- | :--- |
| **Line Endings** | Enforced via `.gitattributes` (`LF` for Python, TypeScript, shell scripts, YAML, and Markdown) so scripts inside Linux containers never fail with `\r` errors. |
| **Process Model** | Stateless FastAPI web workers separated from asynchronous Redis background queue workers (`backend/app/workers/`). |
| **Logging Stream** | Applications write structured JSON logs to `stdout`/`stderr` (never local ad-hoc files inside containers) for clean collection and observability. |
| **Signal Handling** | Web servers and workers handle `SIGTERM` gracefully so in-flight HTTP requests and Redis jobs finish cleanly during deployments. |

---

## 3. Git Workflow & Commit Discipline

1. **Atomic Single-Purpose Commits:** One logical phase or feature slice per commit (`docs:`, `chore:`, `feat:`, `fix:`, `test:`, `sec:`).
2. **Clean Working Tree Before Switching Tasks:** Check `git status` and review `git diff` prior to every commit.
3. **Zero Secrets in Git History:** `.env`, private keys (`*.pem`, `*.key`), and state files remain excluded via `.gitignore`; only `.env.example` templates are committed.
4. **Branch Hygiene:** `main` stays stable and deployable; feature work branches cleanly as the codebase grows, validated by CI checks (Phase 15).
