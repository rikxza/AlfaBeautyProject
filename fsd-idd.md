# PRODUCT ARCHITECTURE SPECIFICATION: THE CONVERSATIONAL COMMERCE ENGINE

**Project:** PT. Alfa Beauty Cosmetica Digital Hub
**Document Type:** Functional Specification Document (FSD) & Interface Data Definition (IDD)
**Governance Level:** Arctic Leaf Enterprise Standard
**Version:** 2.1 (Data Contract Hardening)

## 1. SYSTEM DESIGN THESIS: THE "HEADLESS CATALOG" PATTERN

**Architectural Decision:** Headless Catalog with Decoupled Execution.

- **The Catalog (Head):** Product Discovery & Validation.
- **The Execution (Tail):** WhatsApp/Shopee Deep Linking.

## 2. ACTOR DEFINITION & RBAC SCOPE

Sistem menerapkan *Role-Based Access Control (RBAC)*.

| Actor Role | Access Scope |
| --- | --- |
| **GUEST** | Read Only Catalog. |
| **PARTNER** | Read/Write Inquiry. Access to Credit Module. |
| **AGENT** | Impersonate Partner. Access Sales Attribution. |
| **ADMIN** | Full Access SLA Dashboard. |

## 3. EXPERIENCE LAYER ARCHITECTURE (IA)

### 3.1. State-Driven Sitemap

- **Public Zone:** Home, Catalog (No Price), Auth Gate.
- **Private Zone:** Dashboard (Credit Monitor), Catalog (Pro Price), Inquiry Builder.

## 4. MODULE SPECIFICATIONS

### 4.1. Module: Credit Risk Heuristics

**Component:** `DynamicInquiryButton`

- **Logic:** Fetch `GET /api/credit/status`.
- **State:**
    - `GREEN`: Gap >= 0 → "Kirim Order".
    - `AMBER`: Gap < 0 → "Ajukan Approval".

### 4.2. Module: Agent Impersonation

**Component:** `AgentSessionManager`

- **Logic:** Header Injection `x-agent-id` pada setiap request.

### 4.3. Module: Inventory Confidence

**Component:** `StockAvailabilityBadge`

- **Logic:** Display berdasarkan `Real_Stock - Safety_Buffer` (Rumus di Blueprint).
    - `HIGH` (>10): Ready.
    - `LOW` (1-10): Limited.
    - `ZERO`: Pre-Order.

## 5. INTERFACE DATA DEFINITION (IDD) - JSON SCHEMA

### 5.1. Payload: Inquiry Submission

```json
{
  "meta": {
    "timestamp": "ISO8601_UTC",
    "version": "v1.0",
    "trace_id": "UUID-V4"
  },
  "actor_context": {
    "user_id": "USR_SBY_099",
    "session_mode": "AGENT_IMPERSONATION",
    "agent_id": "SALES_001"
  },
  "financial_context": {
    "tier_snapshot": "TIER_GOLD",
    "pricelist_id": "PL_GOLD_2025Q4",
    "credit_check": {
      "is_override_required": true,
      "exposure_gap": 1500000.00
    },
    "savings_visualized": 150000.00
  },
  "routing_intent": {
    "geo_region": "EAST_JAVA",
    "target_node_id": "SUBDIST_SBY_ALPHA"
  },
  "inquiry_payload": {
    "items": [
      { "sku": "ALF-SHP-01", "qty": 12, "unit_price_snapshot": 120000 },
      { "sku": "MTB-CLR-55", "qty": 24, "unit_price_snapshot": 85000 }
    ],
    "total_estimated_value": 3480000.00
  }
}
```

### 5.2. Payload: Error Responses (Standardized Problem Details)

*Revisi V2.1: Error Schema berbasis RFC 7807*

Backend wajib mengembalikan error terstruktur agar Frontend bisa me-render UI yang tepat.

**Example: Credit Limit Blocked (402 Payment Required)**

- `type`: https://api.alfabeauty.com/errors/credit-blocked
- `title`: Credit Limit Exceeded
- `status`: 402
- `detail`: Your order exceeds the available credit limit by IDR 1,500,000.
- `instance`: /inquiry/submit/TXN-998877
- `extensions`:
    - `current_limit`: 5000000
    - `current_exposure`: 6500000
    - `gap`: 1500000
    - `suggested_action`: REQUEST_OVERRIDE

**Example: Stock Exhausted (409 Conflict)**

- `type`: https://api.alfabeauty.com/errors/stock-exhausted
- `title`: Inventory Allocation Failed
- `status`: 409
- `detail`: Some items are no longer available in the requested quantity.
- `extensions.conflicted_items`:
    - SKU: ALF-SHP-01, Requested: 12, Available: 5

### 5.3. Enum Mapping Reference

*Revisi V2.1: Sinkronisasi dengan Blueprint*

Frontend wajib memetakan kode sistem ke Label UI sesuai tabel ini:

| System Enum (JSON) | UI Label (Bahasa) | Blueprint Term |
| --- | --- | --- |
| `TIER_SILVER` | "Mitra Baru (Cash)" | New Partner |
| `TIER_GOLD` | "Mitra Terverifikasi (Net 14)" | Verified Partner |
| `TIER_PLATINUM` | "Mitra Prioritas (Net 30)" | Priority Partner |

## 6. NON-FUNCTIONAL REQUIREMENTS

- **Latency:** Inquiry Gen < 200ms.
- **Security:** PII Masking & Impersonation Audit.

## 7. ROADMAP

1. Frontend Engineering.
2. Backend API Setup.
3. QA Validation (Scenario: Credit Block & Agent Login).