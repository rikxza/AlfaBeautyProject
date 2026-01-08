# ENTERPRISE ARCHITECTURE DEFINITION: THE UNIFIED COMMERCE PLATFORM

**Entity:** PT. Alfa Beauty Cosmetica
**Standard:** 2026 Enterprise DevOps Governance
**Target Architecture:** Cloud-Native Modular Monolith (Serverless)
**Version:** 2.1 (Dependency Visualization & Cold Start Hardening)

## 1. CORE ARCHITECTURAL PATTERN: DOMAIN-DRIVEN MODULAR MONOLITH

**Decision Record:** Menolak *Distributed Microservices* demi meminimalkan *Operational Complexity* dan *Network Latency* pada tahap *Growth*.

### 1.1. Domain Boundaries Enforcement & Dependency Graph

*Revisi V2.1: Visualisasi Ketergantungan Modul*

Aplikasi dibangun sebagai satu unit deployable (*Monolith*), namun dengan **Strict Module Isolation**. Aliran data bersifat *Unidirectional* untuk mencegah *Cyclic Dependency*.

```mermaid
graph TD
    %% Context Map
    subgraph "Core Domain: Commercial"
        PricingEngine[Pricing Engine]
        CreditLimit[Credit Limit Rules]
    end

    subgraph "Supporting Domain: Supply Chain"
        Inventory[Inventory & Buffer]
        Routing[SLA Routing Logic]
    end

    subgraph "Generic Subdomain: Identity"
        Auth[Auth & RBAC]
        Agent[Agent Masquerade]
    end

    %% Dependencies
    PricingEngine -->|Requires Tier Info| Auth
    CreditLimit -->|Requires Debt Status| ERP_Adapter[(ACL: ERP Adapter)]
    Inventory -->|Syncs Stock| ERP_Adapter
    Routing -->|Requires GeoTag| Auth

    %% Policy
    style ERP_Adapter fill:#f9f,stroke:#333,stroke-width:2px,stroke-dasharray: 5 5
```

### 1.2. Architecture Governance

Mengimplementasikan **ArchUnit** (Java) atau **Dependency Cruiser** (JS/TS) dalam pipeline CI untuk memblokir impor silang yang melanggar grafik di atas.

- *Rule:* `CommercialContext` tidak boleh mengimpor `SupplyChainContext` secara langsung. Komunikasi wajib via *Event Bus* (Internal PubSub).

## 2. INFRASTRUCTURE AS CODE (IaC): IMMUTABLE INFRASTRUCTURE

**Standard:** Terraform (HCL) dengan *Remote State Management*.

### 2.1. Infrastructure Layering

Kami memisahkan *lifecycle* infrastruktur:

- **Layer 0 (Network):** VPC, Subnets, NAT Gateways.
- **Layer 1 (Persistence):** Managed SQL, Redis Cache.
- **Layer 2 (Compute/App):** Cloud Run Service.

## 3. CI/CD PIPELINE: ADVANCED GITOPS WORKFLOW

**Standard:** GitOps Level 4 (Automated Drift Detection).

### 3.1. The "Governance Gauntlet"

Pipeline bertindak sebagai *Quality Gatekeeper*:

1. **Commit Stage:** Linting & Secret Scanning (TruffleHog).
2. **Testing Stage:** Unit Test & Contract Test ([Pact.io](http://Pact.io)).
3. **Business Logic Regression:** Validasi skrip perhitungan Tier Pricing.
4. **Security:** SAST (SonarQube) & Container Scanning (Trivy).

## 4. RUNTIME STRATEGY: SERVERLESS CONTAINERIZATION

**Target:** Google Cloud Run / AWS Fargate.

### 4.1. Concurrency-Based Autoscaling & Cold Start Mitigation

*Revisi V2.1: Realistis terhadap Cold Start*

Klaim "Cold Start < 2s" hanya valid jika kondisi berikut terpenuhi. Jika tidak, latensi bisa mencapai 5-8s.

- **Mitigasi Cold Start:**
    1. **Min Instances Strategy:** Set `min-instances = 1` selama jam kerja (08.00 - 18.00) untuk menjaga container tetap hangat (*warm*). Biaya sedikit naik, tapi UX terjaga.
    2. **DB Connection Pooling:** Menggunakan **Cloud SQL Auth Proxy** (GCP) atau **RDS Proxy** (AWS) untuk memelihara *pool* koneksi database yang persisten, sehingga container baru tidak perlu *handshake* SSL berat ke DB saat startup.
    3. **Secret Caching:** Fetching secrets (API Keys) dari Secret Manager dilakukan saat *Build Time* (disuntikkan sebagai Env Vars) atau di-cache di memori, bukan di-fetch saat *Request Time*.

### 4.2. Resilience Patterns

- **Idempotency:** API `POST` wajib menyertakan `Idempotency-Key`.
- **Graceful Shutdown:** Container menangani `SIGTERM` signal.

## 5. OBSERVABILITY: FULL-STACK TELEMETRY (MELT)

**Standard:** OpenTelemetry (OTel).

### 5.1. Distributed Tracing

Setiap request diberi `Trace-ID`.

- **Value:** Deteksi *bottleneck* (misal: Query ke ERP lambat).

### 5.2. Business-Level Monitoring

Dashboard Grafana menampilkan:

- `lead_routing_latency_ms`: Durasi routing order.
- `erp_sync_error_rate`: Kegagalan sync stok.
- `credit_check_rejection_count`: Order tertahan limit.

## 6. INTEGRATION PATTERNS: RESILIENCE ENGINEERING

### 6.1. The "Anti-Corruption Layer" (ACL)

Integrasi ke Legacy ERP dilakukan melalui ACL Pattern + Circuit Breaker (Resilience4j).

- *Logic:* Jika ERP mati, *fallback* ke cache lokal.

## 7. SECURITY ARCHITECTURE: ZERO TRUST

- **Identity-Aware Proxy (IAP):** Akses Dashboard Admin tanpa VPN.
- **Least Privilege:** Service Account dengan izin minimal.

## 8. DEVOPS ROADMAP

- **Phase 1:** Core Engineering (Terraform, Docker).
- **Phase 2:** Governance (Policy, Circuit Breaker).
- **Phase 3:** Intelligence (Observability, Dashboard).