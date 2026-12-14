# Functional Specification — Cloud Kicks Data 360 Foundation

| Field | Value |
|-------|--------|
| Document ID | FSD-CKD360-2026-001 |
| Version | 1.0 |
| Related BRD | BRD-CKD360-2026-001 |

---

## 1. Purpose

Specify user-facing and operational behavior for CKD360 across ingest, model, identity, segment, insight, and activation — aligned to the Unlock Your Data with Data 360 trail.

---

## 2. Actors

| Actor | Capabilities |
|-------|----------------|
| Data 360 Architect | Setup, connectors, data kits, IR, spaces |
| Data Engineer | Streams, transforms, mappings, SQL insights |
| Marketing Ops | Segments, activations, related attributes |
| Analyst | Calculated insights, Insights Builder |
| Security Officer | Consent, ethics, space policy |
| Agentforce Builder | Consume unified profile / insights (pilot) |

---

## 3. Capability areas

### 3.1 Core capabilities (awareness → requirements)

- Unified profile across Salesforce and beyond  
- Personalized real-time experiences (CRM, marketing, commerce)  
- Data spaces for isolation  
- Ethical personalization practices  

### 3.2 Setup & administration

- Enable Data 360; assign permission sets  
- Configure source connections in Data 360 Setup  
- Package with **managed packages / data kits**  
- Optional: AgentExchange solutions  

### 3.3 Connect & model

| Concept | Function |
|---------|----------|
| Data Stream | Ingest from connector / bundle / file |
| Data Lake Object (DLO) | Landing structure for ingested data |
| Transform (streaming/batch) | Clean/prepare before or after land |
| Data Model Object (DMO) | Customer 360 semantic model |
| Relationships | Link DMOs; resolve orphans in graph view |

**MVP entities:** Individual, Contact Point Email/Phone, Unified Individual (post-IR), Party Identification, Sales Order (if commerce), Engagement (if available).

### 3.4 Identity resolution

1. Create ruleset on **Individual** (optional 4-char ruleset ID).  
2. Configure **match rules** (e.g., Fuzzy Name + Normalized Email).  
3. Configure **reconciliation rules** (source of truth priority).  
4. Publish; monitor Processing History; validate in Profile Explorer.  
5. Optional second ruleset for A/B.

### 3.5 Segment & insights

| Feature | MVP use |
|---------|---------|
| Segmentation | Unified Individual filters + consent |
| Calculated Insights | Lifetime value / order counts |
| SQL Insights | Advanced metrics |
| Insights Builder | Marketer-friendly metrics |
| Agentforce connection | Pilot grounded answers |

**Example segment (Cloud Kicks):**  
`Product Category = Running AND Order Date >= Last 90 Days` AND consent email = opted in.

### 3.6 Act on data

| Feature | MVP use |
|---------|---------|
| Activation | Publish segment → Activation Target (e.g., Marketing Cloud Engagement DE) |
| Related attributes | Name, email, preference flags in payload |
| Data Action | Push event/flag into CRM when condition met |
| Troubleshooting | Timing dependencies, auth, attribute mapping |

---

## 4. UI / navigation expectations

From Data 360 home tabs (conceptual):

1. Data Streams / DLOs / Data Model  
2. Data Explorer / Profile Explorer  
3. Identity Resolutions  
4. Calculated Insights  
5. Segments & Activations  
6. Data 360 Setup (gear)

---

## 5. Non-goals

- Full warehouse replacement  
- Building custom CDP UI outside Salesforce  
- Activating without consent filters  

---

## 6. Traceability

| BR | FSD |
|----|-----|
| BR-01 | 3.2 |
| BR-02–03 | 3.3 |
| BR-04 | 3.4 |
| BR-05–06 | 3.5 |
| BR-07 | 3.6 |
| BR-08 | 3.2 packaging |
| BR-09 | 3.1 ethics + SEC |
| BR-10–11 | 3.5 Agentforce / 3.6 Data Action |
