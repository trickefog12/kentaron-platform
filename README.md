# KENTARON — Multi-Tenant AI Workforce Platform

KENTARON is a multi-tenant B2B AI SaaS platform built to automate repetitive operational work for small and medium businesses — starting with **human-in-the-loop email operations** (triage, company-knowledge-grounded reply drafting, and explicit approval before anything is sent).

> **Note on source visibility:** KENTARON is an active commercial product, so its production repository is kept private. This repository documents the architecture, engineering decisions, and UI — I am happy to walk through the live codebase during technical interviews.

---

## System Architecture

```mermaid
flowchart LR
    User[Org Admin / Team Member] -->|HTTPS| Caddy[Caddy Reverse Proxy]
    Caddy --> Frontend[Next.js 16 + TypeScript UI]
    Caddy --> Backend[FastAPI Backend]
    Backend --> Auth[JWT + Argon2 Auth & RBAC]
    Backend --> Tenant[Org-Scoped Data Layer<br/>SQLModel / SQLite]
    Backend --> LLM[LiteLLM Abstraction<br/>Company Knowledge + Rules]
    Backend --> Approval[Draft & Approve Gate<br/>/approvals]
    Approval -->|Explicit Human Approval<br/>+ Org Feature Flag| Mail[Outbound Email Dispatch]
```

---

## Key Engineering Highlights

### 1. Multi-Tenant Isolation & RBAC
- Every operational record, configuration, and AI draft is scoped by `organization_id` derived from the authenticated session.
- Role-based access separates platform admins, organization admins, and team members; cross-tenant requests and unauthorized admin mutations are blocked with `403` and covered by automated tests.

### 2. Human-in-the-Loop AI Drafting & Safety Gates
- Incoming operational emails are analyzed and turned into editable draft replies in `/approvals`.
- Prompts are grounded in each organization's own profile: industry template, services, tone, escalation contact, custom reply rules, and up to 20,000 characters of trusted company knowledge (`knowledge_text`).
- Outbound sending is protected by an explicit per-organization gate (`outbound_dispatch_enabled`) that cannot be toggled via standard config endpoints, ensuring AI never sends unapproved messages.

### 3. Security & Auth Hygiene
- Password hashing with **Argon2** (`pwdlib[argon2]`), stateless **JWT** auth (`PyJWT`), and encrypted secret storage (`cryptography`).
- Password reset routes enforce `Referrer-Policy: no-referrer` at the Caddy reverse proxy layer to prevent token leakage.
- Strict input validation on organization configuration updates (IANA timezones, field length bounds, email format validation, and explicit `null` handling).

### 4. Forward-Only Migrations & Operational Safety
- Schema changes use versioned, forward-only SQL migrations (`scripts/migrate.py`) supporting read-only dry runs, schema state probes, and automatic pre-migration database backups.
- Production operations include automated backup scripts and restore-drill integrity checks.

### 5. Automated Testing & CI
- **734+ automated `pytest` tests** running in GitHub Actions CI covering multi-tenant isolation, authentication, config validation, migration idempotency, and AI reply-drafting behavior.

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Backend** | Python, FastAPI, Uvicorn, SQLModel, Pydantic Settings |
| **AI / LLM** | LiteLLM (provider-agnostic routing), OpenAI API |
| **Frontend** | Next.js 16, React 19, TypeScript, Tailwind CSS v4, Framer Motion |
| **Auth & Security** | PyJWT, Argon2 (`pwdlib`), `cryptography`, Caddy security headers |
| **Infrastructure** | Docker, Docker Compose, Caddy (automatic TLS), SQLite / PostgreSQL-ready |
| **Quality & CI** | Pytest (734+ tests), GitHub Actions, ESLint |

---

## Screenshots

<!-- Drop 2–3 screenshots into docs/screenshots/ and uncomment below -->
<!--
### Draft & Approve Queue (`/approvals`)
![Approvals Queue](docs/screenshots/approvals.png)

### Organization Onboarding Wizard (`/onboarding`)
![Onboarding Wizard](docs/screenshots/onboarding.png)

### Company Knowledge & AI Reply Settings (`/settings`)
![Company Knowledge Settings](docs/screenshots/settings.png)
-->

---

## Author

**Christos Vatistas** — Founder & Solo Developer  
[GitHub](https://github.com/trickefog12) · [LinkedIn](https://www.linkedin.com/in/christos-vatistas-9b4862274/)
