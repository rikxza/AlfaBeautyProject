# IMPLEMENTATION STRATEGY & WORK BREAKDOWN STRUCTURE (WBS)

**Project:** PT. Alfa Beauty Cosmetica Digital Hub
**Document Type:** Execution Roadmap & WBS
**Methodology:** Hybrid Agile
**Version:** 2.0 (Loyalty Engine Included)

## 1. EXECUTIVE SUMMARY

Strategi "Backend-First, Integration-Heavy" tetap menjadi andalan. Kita memprioritaskan saluran data (ERP/WA) sebelum UI.

## 2. TEAM COMPOSITION

- Solutions Architect (Lead)
- Backend Engineer (Go/Node)
- Frontend Engineer (React)
- DevOps Engineer
- QA Engineer

## 3. MASTER TIMELINE

- **Phase 1:** Infra & Sprint Zero.
- **Phase 2:** Core Backend (Auth, Commercial, **Loyalty**).
- **Phase 3:** Frontend & Experience.
- **Phase 4:** Hardening & UAT.

## 4. DETAILED WORK BREAKDOWN STRUCTURE (WBS)

Estimasi dalam **Man-Days (MD)**.

### EPICS 1: INFRASTRUCTURE & DEVOPS (Total: 12 MD)

- 1.1 Cloud Provisioning (Terraform). (4 MD)
- 1.2 CI/CD & Governance (ArchUnit, SonarQube). (5 MD)
- 1.3 Observability (OTel, Grafana). (3 MD)

### EPICS 2: BACKEND CORE SERVICES (Total: 42 MD)

*Revisi V2.0: Penambahan Loyalty Engine*

- **2.1 Auth & Identity Module**
    - JWT, RBAC Middleware. (5 MD)
- **2.2 Commercial Module (The Brain)**
    - Credit Limit Heuristics. (4 MD)
    - Tier-based Pricing Engine. (5 MD)
- **2.3 Loyalty & Rewards Engine (NEW)**
    - **Logic:** Multiplier Point Calculation (Base x Multiplier). (3 MD)
    - **Logic:** Invoice Payment Listener (Trigger point cair saat lunas). (2 MD)
    - **Logic:** Fixed Redemption Catalog API. (2 MD)
- **2.4 Integration: Legacy ERP**
    - ACL Adapter, Stok Sync, Credit Handshake. (11 MD)
- **2.5 Integration: WhatsApp & Routing**
    - SLA Routing Algo, WA Payload, Latency Tracker. (10 MD)

### EPICS 3: FRONTEND EXPERIENCE (Total: 30 MD)

- **3.1 Component Library** (Tailwind/Chakra). (7 MD)
- **3.2 Logic Components** (DynamicButton, AgentManager). (6 MD)
- **3.3 Public Pages** (Catalog, Deep-link). (7 MD)
- **3.4 Private Pages** (Inquiry Builder, Dashboard). (10 MD)

### EPICS 4: QUALITY ASSURANCE & UAT (Total: 15 MD)

- 4.1 Automated Testing (Unit & E2E). (10 MD)
- 4.2 UAT Support. (5 MD)

## 5. RESOURCE CALCULATION

Total Effort meningkat akibat penambahan modul Loyalty dan pengerasan DevOps.

| Discipline | Est. Total Man-Days |
| --- | --- |
| **DevOps** | 12 MD |
| **Backend** | 42 MD (Naik dari 35) |
| **Frontend** | 30 MD |
| **QA/Tester** | 15 MD |
| **PM/Architect** | 20 MD |

**Total Project Effort:** +/- **119 Man-Days** (Estimasi durasi kalender: 3.5 - 4 Bulan).

## 6. RISK MITIGATION

1. ERP Access Stability.
2. WA Pricing Changes.
3. User Resistance.

## 7. NEXT STEP

WBS ini sekarang lengkap dan mencakup seluruh fitur yang dijanjikan di Blueprint, termasuk Loyalty. Siap untuk kalkulasi RAB final.