# CKD360 Diagram Sources (Mermaid)

---

## 1. Trail-to-value pipeline

```mermaid
flowchart LR
  A[Capabilities] --> B[Setup]
  B --> C[Connect & Model]
  C --> D[Identity]
  D --> E[Segment & Insights]
  E --> F[Activate / Act]
```

---

## 2. Identity resolution

```mermaid
flowchart TB
  S1[CRM Individual] --> M[Match Rules]
  S2[Commerce Individual] --> M
  S3[File Individual] --> M
  M --> R[Reconciliation]
  R --> U[Unified Individual]
  U --> P[Profile Explorer]
```

---

## 3. Consent-aware activation

```mermaid
flowchart LR
  UI[Unified Individual] --> SEG[Segment + Consent]
  SEG --> AT[Activation Target]
  AT --> CH[Marketing Channel]
  UI --> DA[Data Action]
  DA --> CRM[CRM]
```

---

## 4. Packaging

```mermaid
flowchart LR
  DEV --> KIT[Data Kit]
  KIT --> UAT --> PROD
  GIT[GitHub docs/CRM meta] --> GS[Gearset]
  GS --> CRMENV[CRM envs]
```
