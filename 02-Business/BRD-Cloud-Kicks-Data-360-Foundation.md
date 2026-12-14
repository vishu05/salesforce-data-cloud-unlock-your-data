# Business Requirements Document (BRD)

## Cloud Kicks Data 360 Foundation (CKD360)

| Field | Value |
|-------|--------|
| Document ID | BRD-CKD360-2026-001 |
| Version | 1.0 |
| Status | Draft for stakeholder review |
| Trail alignment | [Unlock Your Data with Data 360](https://trailhead.salesforce.com/content/learn/trails/unlock-your-data-with-data-cloud) |
| Owner | Product Manager (MGR) |
| Approvers | Business Sponsor, Architecture, Security, Marketing Ops |

---

## 1. Executive summary

CKD360 implements **Salesforce Data 360** (formerly Data Cloud) for Cloud Kicks so marketing, commerce, service, and sales share a **unified customer profile**. The program ingests CRM + commerce + engagement data, resolves identity, builds segments and insights, and **activates** audiences — with ethical use and consent as first-class requirements.

**Business outcome:** one trusted Individual profile, higher personalization relevance, faster activation to channels, and a foundation for **Agentforce** grounded in harmonized data.

---

## 2. Business problem

| Pain | Impact |
|------|--------|
| Customer data siloed in CRM, commerce, email, support | Incomplete journeys; conflicting “truth” |
| Duplicate identities across systems | Double-sends; broken attribution |
| Segments built in channel tools only | Slow time-to-campaign; inconsistent audiences |
| Limited real-time insight into behavior | Missed moments for personalization |
| Unclear consent / ethical personalization | Compliance and brand risk |

---

## 3. Goals & success metrics

| Goal | Metric | Target (90 days post go-live) |
|------|--------|-------------------------------|
| Unified customer view | % individuals with ≥2 source systems linked | ≥ 70% of active customers |
| Identity quality | Consolidation rate within agreed band; false-merge rate | False merges &lt; 1% (sampled) |
| Activation speed | Time from segment publish → channel ready | ≤ 1 business day for standard activations |
| Personalization relevance | Campaign engagement lift vs control | ≥ +10% CTR or conversion |
| Trust / ethics | Consent attributes mapped & enforced in segments | 100% activated segments honor consent |
| Agentforce readiness | Data graph / insights available to agents | Pilot Agentforce use case live |

---

## 4. Scope

### 4.1 In scope (MVP — MoSCoW Must)

- Provision Data 360; assign Architect / User permission sets
- Data spaces strategy (default + brand/region if required)
- Connect CRM (Sales/Service) data streams; map to Customer 360 DMOs
- Connect one secondary source (B2C Commerce **or** Marketing engagement export)
- Streaming and/or batch transforms for clean/normalize keys
- Identity Resolution ruleset on **Individual** → Unified Individual / profiles
- 2–3 published segments (e.g., Running shoe buyers last 90 days)
- Calculated insights + at least one activation target
- Ethical personalization checklist + consent mapping
- Data kits / packaging path for Dev → Prod

### 4.2 Should

- Insights Builder + SQL insights for advanced metrics
- Data Actions for near-real-time CRM updates
- Agentforce + Data 360 connection (pilot)
- AgentExchange solution evaluation

### 4.3 Could (Phase 2)

- Additional data spaces (franchise / region isolation)
- Streaming insights for real-time triggers
- Multi-brand activation targets
- Full B2C Commerce shopper personalization suite

### 4.4 Won’t (this release)

- Replace all enterprise warehouses
- Custom CDP outside Salesforce
- Unconsented third-party enrichment

---

## 5. Personas

| Persona | Needs |
|---------|--------|
| Data 360 Architect / Admin | Setup, connectors, data kits, troubleshooting |
| Data Engineer | Streams, DLO→DMO mapping, transforms |
| Marketing Ops | Segments, activations, related attributes |
| Analyst | Calculated / SQL insights |
| Security / Privacy | Consent, data spaces, ethical use |
| Agentforce Builder | Harmonized profile + insights for agents |
| Sponsor | Milestone plan, ROI, certification readiness |

---

## 6. Solution overview

```mermaid
flowchart LR
  subgraph Sources
    CRM[Salesforce CRM]
    COM[B2C Commerce]
    ENG[Engagement / Files]
  end
  subgraph Data360["Data 360"]
    DS[Data Streams]
    DLO[Data Lake Objects]
    TF[Streaming / Batch Transforms]
    DMO[Customer 360 DMOs]
    IR[Identity Resolution]
    UP[Unified Profiles]
    SEG[Segments]
    CI[Insights]
    ACT[Activations / Data Actions]
  end
  subgraph Act
    MC[Marketing Cloud / Channels]
    AF[Agentforce]
    CRM2[CRM updates]
  end
  CRM --> DS
  COM --> DS
  ENG --> DS
  DS --> DLO --> TF --> DMO --> IR --> UP
  UP --> SEG --> ACT
  UP --> CI --> ACT
  ACT --> MC
  ACT --> CRM2
  UP --> AF
  CI --> AF
```

---

## 7. Functional requirements (summary)

| ID | Requirement | Priority |
|----|-------------|----------|
| BR-01 | Provision Data 360 and configure admin access | Must |
| BR-02 | Ingest and map CRM contacts/individuals to Customer 360 model | Must |
| BR-03 | Ingest ≥1 additional customer data source | Must |
| BR-04 | Configure identity resolution with match + reconciliation rules | Must |
| BR-05 | Publish segments on Unified Individual with consent filters | Must |
| BR-06 | Create calculated insights for engagement / value | Must |
| BR-07 | Activate at least one segment to an approved target | Must |
| BR-08 | Package configuration via data kits for promotion | Must |
| BR-09 | Apply ethical personalization practices | Must |
| BR-10 | Connect Data 360 context to Agentforce (pilot) | Should |
| BR-11 | Implement data actions for operational alerts | Should |

---

## 8. Non-functional requirements

| Area | Requirement |
|------|-------------|
| Security | Least-privilege permsets; connector secrets in secure stores |
| Privacy | Consent objects mapped; honor opt-outs in activation |
| Isolation | Data spaces for brand/region when mandated |
| Observability | Monitor stream freshness, IR processing history, activation errors |
| Deployability | Prefer metadata + data kits; Gearset/CLI promotion |
| Training | Architect + Marketing Ops enablement before go-live |

---

## 9. Assumptions & risks

| Assumption / Risk | Mitigation |
|-------------------|------------|
| Special Data 360 org / license available for build | Confirm license; trail org for learning only (14-day) |
| Source data quality poor (emails/phones) | Pre-clean + transforms before IR |
| Over-aggressive match rules → false merges | A/B second ruleset; Profile Explorer sampling |
| Activation latency surprises | Document SLAs; related attributes planning |
| Ethics / regional regs | Legal review of personalization use cases |

---

## 10. Acceptance criteria (program)

- [ ] Data streams healthy; row counts validated in Data Explorer
- [ ] DMO mappings reviewed; no critical orphan objects for MVP entities
- [ ] Identity ruleset published; sample unified profiles verified
- [ ] ≥2 segments published with consent conditions
- [ ] ≥1 calculated insight returns expected metric
- [ ] ≥1 activation succeeds to target
- [ ] Data kit promotes config Dev → UAT without manual rebuild
- [ ] Ethical / consent checklist signed by Security + Marketing

---

## 11. Approvals

| Role | Name | Date | Sign-off |
|------|------|------|----------|
| Business Sponsor | | | |
| Architecture | | | |
| Security / Privacy | | | |
| Marketing Ops | | | |
| Product Manager | | | |
