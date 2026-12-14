# Gearset & Data Kit Deployment Guide — CKD360

**Document ID:** DEP-GS-CKD360-2026-001  
**Audience:** Release Manager, Data 360 Architect, Admin  
**Tools:** Data 360 Data Kits · Salesforce CLI · [Gearset](https://gearset.com) (CRM-side)

---

## 1. Purpose

Promote CKD360 configuration **Dev → UAT → Production** using **Data Kits** for Data 360 assets and **Gearset/DX** for any CRM metadata, with GitHub as documentation + CRM source of truth.

---

## 2. Topology

```mermaid
flowchart LR
  DEV[Dev Data 360] -->|Data Kit| UAT[UAT]
  UAT -->|Data Kit + CAB| PROD[Production]
  GIT[GitHub docs + force-app] -->|Gearset| CRM[CRM metadata envs]
```

| Channel | What moves |
|---------|------------|
| Data Kit | Streams, mappings, transforms, IR, segments, insights, activations (as supported) |
| Gearset / `sf` | CRM permission sets, flows, custom fields used with Data Actions |

---

## 3. Data kit include checklist

- [ ] Data streams / connector references  
- [ ] DLO / DMO mappings & relationships  
- [ ] Streaming / batch transforms  
- [ ] Identity resolution ruleset(s)  
- [ ] Calculated / SQL / Builder insights  
- [ ] Segments  
- [ ] Activation definitions (targets often re-auth in each env)  
- [ ] Matching **data space** exists in target  

---

## 4. Promotion steps

1. Freeze config in Dev; run UAT script smoke.  
2. Add components to **DevOps data kit**.  
3. Export / retrieve kit artifacts into versioned storage (per Salesforce docs).  
4. Ensure target org has Data 360 enabled + data space.  
5. Deploy kit to UAT; re-authenticate activation targets.  
6. Business UAT sign-off.  
7. CAB → deploy to Prod.  
8. Post-deploy checklist.  
9. Archive Gearset/kit results locally under `06-Deployment/releases/` (do not commit secrets).

### CLI pattern (CRM-side / retrieved metadata)

```bash
sf project deploy start --manifest package.xml -o <targetAlias> --wait 30
```

---

## 5. Post-deploy checklist

- [ ] Streams scheduled / healthy  
- [ ] Explorer row counts in expected range  
- [ ] IR ruleset published; processing history OK  
- [ ] Segments republished if required  
- [ ] Activation target credentials valid  
- [ ] Test activation of small segment  
- [ ] Consent filters still present  
- [ ] Insights recalculated  

---

## 6. Secrets

Never store in Git:

- Connector keys, S3 secrets, MC auth  
- Gearset tokens  
- Org passwords / frontdoor OTPs  

---

## 7. Rollback

1. Pause productions activations.  
2. Redeploy previous known-good kit revision if available.  
3. For IR changes, document profile impact before reverting rules.  
4. CRM Gearset rollback for `force-app` only.

---

## 8. Related docs

- `04-Procedures/End-to-End-Procedure.md`  
- `05-Functional-Technical/Technical-Design.md`
