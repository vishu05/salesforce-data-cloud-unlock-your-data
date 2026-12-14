# Technical Design — Cloud Kicks Data 360 Foundation

| Field | Value |
|-------|--------|
| Document ID | TDD-CKD360-2026-001 |
| Version | 1.0 |
| Related FSD | FSD-CKD360-2026-001 |
| Product | Salesforce Data 360 (Data Cloud) |

---

## 1. Architecture overview

```mermaid
flowchart TB
  subgraph Ingest
    C1[CRM Connector / Sales Bundle]
    C2[Commerce / S3 / File]
  end
  subgraph Lake
    DLO1[DLO Contact]
    DLO2[DLO Order]
  end
  subgraph Prep
    ST[Streaming Transform]
    BT[Batch Transform]
  end
  subgraph Model
    DMO[Customer 360 DMOs]
    REL[DMO Relationships]
  end
  subgraph Unify
    IR[Identity Ruleset]
    UI[Unified Individual + Contact Points]
  end
  subgraph Consume
    SEG[Segments]
    CI[Insights]
    ACT[Activations]
    DA[Data Actions]
    AF[Agentforce]
  end
  C1 --> DLO1 --> ST --> DMO
  C2 --> DLO2 --> BT --> DMO
  DMO --> REL --> IR --> UI
  UI --> SEG --> ACT
  UI --> CI
  CI --> ACT
  UI --> DA
  UI --> AF
  CI --> AF
```

---

## 2. Data model (MVP)

```mermaid
erDiagram
  INDIVIDUAL ||--o{ CONTACT_POINT_EMAIL : has
  INDIVIDUAL ||--o{ CONTACT_POINT_PHONE : has
  INDIVIDUAL ||--o{ PARTY_IDENTIFICATION : has
  INDIVIDUAL ||--o{ SALES_ORDER : places
  UNIFIED_INDIVIDUAL ||--o{ INDIVIDUAL : unifies
  UNIFIED_INDIVIDUAL ||--o{ CONTACT_POINT_EMAIL : exposes
  SALES_ORDER {
    string product_category
    date order_date
    currency amount
  }
```

Full mapping workbook: `docs/data-dictionary/dmo-mapping-workbook.md`

---

## 3. ADRs

### ADR-001 — Streaming vs batch transforms

**Decision:** Streaming transforms for identity keys (email/phone normalize); batch for heavy historical order reshaping.  
**Why:** Real-time match quality vs cost/complexity of large history.

### ADR-002 — Data spaces

**Decision:** MVP uses **default** data space; introduce brand/region space only if legal isolation required.  
**Why:** Simpler IR and activation; revisit for franchise model.

### ADR-003 — Identity match starter rule

**Decision:** Start with **Fuzzy Name + Normalized Email**; reconciliation prefers CRM for name, commerce for order attributes.  
**Why:** Trail/best-practice balance of consolidation vs false merges; tune via second ruleset.

---

## 4. Identity resolution design

| Item | Spec |
|------|------|
| Primary DMO | Individual |
| Ruleset ID | `CK` (example; immutable once set) |
| Ruleset name | CK Unified Individuals |
| Match | Fuzzy Name + Normalized Email (extend phone later) |
| Reconciliation | Ranked sources: CRM > Commerce > File |
| Validation | Profile Explorer sample of 25 known customers |
| Ops | Review Processing History weekly |

---

## 5. Insights design

| Insight | Type | Grain | Logic (conceptual) |
|---------|------|-------|--------------------|
| CK_Lifetime_Order_Value | Calculated | Unified Individual | SUM(Order.Amount) |
| CK_Orders_90d | Calculated | Unified Individual | COUNT orders last 90 days |
| CK_Engagement_Score | SQL / Builder | Unified Individual | Weighted opens/clicks (if engagement present) |

---

## 6. Segment & activation design

| Segment | Population logic | Activation |
|---------|------------------|------------|
| CK_Running_Buyers_90d | Category=Running AND OrderDate≥90d AND Email consent | MC Engagement DE (or approved target) |
| CK_SOM_Subscribers | Commerce/CRM flag Shoe of Month + consent | Email journey |
| CK_High_LTV | LTV insight ≥ threshold | CRM Data Action / VIP journey |

**Related attributes:** First Name, Last Name, Email, LTV, Preferred Channel.

---

## 7. Packaging & promotion

| Artifact | Mechanism |
|----------|-----------|
| Data 360 config | **Data kits** (DevOps) |
| CRM-side metadata | Salesforce DX `force-app` + Gearset |
| Secrets | Org connections / secret store — never Git |

Retrieve/deploy pattern (conceptual):

```bash
# After data kit retrieve into project
sf project deploy start --manifest package.xml -o <target>
```

Target data space must exist before kit deploy.

---

## 8. Environments

| Env | Purpose |
|-----|---------|
| Trail / trial Data 360 org | Learning (14-day); not production |
| Dev | Build streams/IR/segments |
| UAT | Business acceptance with synthetic/anonymized data |
| Prod | Live connectors + activations |

---

## 9. Security

- Permission sets: Data 360 Architect vs User  
- No guest access to Profile Explorer PII  
- Consent filters mandatory on activations  
- Encryption / regional hosting per Salesforce trust docs  

---

## 10. Risks

| Risk | Mitigation |
|------|------------|
| False merges | Conservative rules; A/B ruleset; sampling |
| Stale streams | Monitoring + ADM runbook |
| Activation timing | Document dependencies; INT troubleshooting |
| Kit gaps | Explicit include list for IR, segments, insights |
