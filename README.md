# AAFI — Multi-Tenant Cloud Clinic Management SaaS (Showcase)

> **Note:** This repository is a public **engineering & architecture showcase**. Application source code is kept private to protect proprietary multi-tenant healthcare workflows.

**Status:** Functional Multi-Tenant MVP running in cloud staging *(not commercially deployed; no paying clinic customers yet)*

---

## Overview
AAFI is an end-to-end multi-tenant healthcare SaaS designed to unify appointment scheduling, billing/POS, electronic medical records, prescriptions, inventory, insurance, and clinic-branded patient portals across three operating models:
- Individual clinics
- Multi-specialty clinics
- Medical centers

## System Architecture

```mermaid
flowchart LR
    C["Clinic Staff & Patients (63 Next.js Pages)"] --> Auth["JWT / HttpOnly Cookies + Google One Tap"]
    Auth --> RBAC["3-Tier RBAC + Rate Limiting (Upstash Redis)"]
    RBAC --> API["143 REST API Endpoints (31 Business Modules)"]
    API --> Tenant["Tenant Isolation Layer + AES-256 PHI Encryption"]
    Tenant --> DB[("PostgreSQL / Neon (56 Tables)")]
    API --> Mon["Sentry (Automated PHI Redaction)"]
```

## Engineering Scale & Verification
- **Database Schema:** **56 PostgreSQL tables** (Drizzle ORM) with strict tenant data isolation and **AES-256 encryption** for sensitive medical fields.
- **Backend & Frontend:** **143 API endpoints** across **31 business modules** (12 operational workflows) and **63 frontend pages**.
- **Clinical & Operational Flows:** Executive dashboard, reception scheduling, POS with thermal/A4 printing, doctor examination screen, QR-enabled prescriptions, insurance/inventory tracking, and per-clinic patient portals.
- **Security & Quality:** **14/14 PHI-redaction tests passed**, tenant isolation test suite, Docker containerization, and GitHub Actions CI/CD.

## Visual Previews

### Executive Dashboard
![AAFI Executive Dashboard](docs/images/marketing_dashboard_hero.png)

### Doctor Examination Suite
![AAFI Doctor Suite](docs/images/marketing_doctor_suite.png)

### Reception & Scheduling View
![AAFI Reception View](docs/images/marketing_reception_view.png)

## Tech Stack
`Next.js 15` · `React 19` · `TypeScript` · `Tailwind CSS 4` · `Radix UI` · `shadcn/ui` · `TanStack Query` · `Zustand` · `Zod` · `PostgreSQL` · `Neon Serverless` · `Drizzle ORM` · `Upstash Redis` · `AES-256` · `Sentry` · `Docker` · `GitHub Actions` · `Vitest`
