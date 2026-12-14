# End-to-End Procedure — Cloud Kicks Data 360 Foundation

| Field | Value |
|-------|--------|
| Document ID | E2E-CKD360-2026-001 |
| Audience | Architect, Admin, Data Engineer, Marketing Ops, Release Manager |

---

## 1. Purpose

Operate the full path: **capabilities → setup → connect/model → identity → segment/insights → activate**, matching the Unlock Your Data with Data 360 trail.

---

## 2. Preconditions

- [ ] Data 360 license (or trail special org for learning)  
- [ ] Admin / Architect access  
- [ ] Source system credentials (CRM; commerce or file)  
- [ ] Approved ethics / consent checklist  
- [ ] Non-PII synthetic data for early tests  

**Note:** Regular Trailhead Playgrounds do **not** support Data 360 hands-on challenges.

---

## 3. Phase A — Core capabilities & ethics

1. Review Data 360 value: unified profile, personalization, open platform.  
2. Confirm use cases: marketing segments, commerce personalization, service context, Agentforce.  
3. Complete ethical personalization checklist (purpose limitation, consent, fairness, transparency).  
4. Decide data space strategy (ADR-002).

---

## 4. Phase B — Set up and administer

1. Enable / provision Data 360.  
2. Create users; assign **Data 360 Architect** and user permission sets.  
3. Open Data 360 Setup (gear); complete connector prerequisites.  
4. Create default data space; document naming.  
5. Skim packaging / data kits approach for later promotion.  
6. Optional: review AgentExchange Data 360 solutions.

---

## 5. Phase C — Connect and model

### C1. Ingest

1. Create CRM data stream (Sales/Service bundle or connector).  
2. Verify DLO creation and row counts in **Data Explorer**.  
3. Add secondary stream (Commerce or file).  

### C2. Transform

1. Streaming transform: normalize email/phone.  
2. Batch transform: reshape historical orders if needed.  

### C3. Map to Customer 360

1. Map Contact → Individual + Contact Point Email (and Phone if present).  
2. Map orders / engagements to DMOs.  
3. Open graph view; create required DMO relationships; resolve critical orphans.  

---

## 6. Phase D — Resolve identity

1. Identity Resolutions → **New** → Individual entity.  
2. Set ruleset ID (immutable) and name (e.g., `CK Unified Individuals`).  
3. Configure match rules (start: Fuzzy Name + Normalized Email).  
4. Configure reconciliation source priority.  
5. Save / publish; wait for processing.  
6. **Profile Explorer:** validate 10–25 known customers.  
7. Review **Processing History** (match & consolidation rates).  
8. Optional: second ruleset for A/B.

---

## 7. Phase E — Segment and insights

1. Create calculated insight(s) (e.g., lifetime order value).  
2. Optional: SQL insight / Insights Builder metric.  
3. Create segment on **Unified Individual** with AND containers + **consent**.  
4. Publish segment; confirm approximate population.  
5. (Should) Configure Agentforce to use Data 360 context for pilot Q&A.

---

## 8. Phase F — Act on data

1. Configure **Activation Target** (auth to Marketing Cloud or approved channel).  
2. Activate segment with **related attributes**.  
3. Confirm records in target (often 15–30 minutes for MC Engagement DE).  
4. Optional: create **Data Action** for CRM operational flag.  
5. Troubleshoot: auth, timing dependencies, missing attributes, consent filters.

---

## 9. UAT script

| Step | Action | Expected |
|------|--------|----------|
| 1 | Refresh CRM stream | New/updated rows in Explorer |
| 2 | Confirm DMO mapping | Individual + email populated |
| 3 | Run / wait IR | Unified profile links sources |
| 4 | Open Profile Explorer | Sample customer merged correctly |
| 5 | Publish segment | Population &gt; 0; consent applied |
| 6 | Activate | Members appear in target |
| 7 | Insight check | Metric matches hand calc on sample |

Sign-off: ________________ Date: ________

---

## 10. Training & go-live

1. Train Architects on Setup, IR, kits.  
2. Train Marketing Ops on segments/activations.  
3. Promote via data kit (see Deployment guide).  
4. Hypercare: stream freshness + activation failures.  
5. Schedule 30/60/90 metric review.

---

## 11. Rollback

- Pause activations first.  
- Revert data kit / prior package version where supported.  
- Do not blindly rebuild IR rules without sampling impact.  
- Document incident in release notes.
