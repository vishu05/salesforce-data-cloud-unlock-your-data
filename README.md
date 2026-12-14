# Cloud Kicks Data 360 Foundation (CKD360)

Standalone Salesforce **Data 360** implementation pack for Cloud Kicks: unify CRM and commerce data, resolve identity, segment audiences, compute insights, and activate to marketing channels — with consent and ethical personalization built in.

**Platform:** Salesforce Data 360  
**Delivery model:** Agile (Scrum, 2-week sprints)

---

## What’s in this pack

| Folder | Deliverable |
|--------|-------------|
| `01-Agile/` | Backlog, sprint plan, work items by role (Admin / Dev / Security / Architecture / Manager / Integration) |
| `02-Business/` | Business Requirements Document (BRD) with diagrams |
| `03-Presentation/` | Stakeholder PowerPoint (HTML deck) |
| `04-Procedures/` | End-to-End setup → activate procedure |
| `05-Functional-Technical/` | Functional Specification + Technical Design |
| `06-Deployment/` | Gearset / Data Kit deployment guide |
| `07-Assets/` | Mermaid diagram sources |
| `docs/` | Ethical checklist + DMO mapping workbook |
| `force-app/` | CRM-side permission set placeholder for Data Actions |
| `scripts/` | UAT checklist |

---

## Solution phases

| # | Phase | Capability |
|---|-------|------------|
| 1 | Foundations | Use cases, data spaces, ethics |
| 2 | Platform setup | Provisioning, users/permsets, connectors, data kits |
| 3 | Connect & model | Data streams, DLOs, Customer 360 DMOs, transforms |
| 4 | Identity | Match & reconciliation rules, Unified Individual |
| 5 | Segment & insight | Segments, calculated / SQL / Builder insights, Agentforce context |
| 6 | Act | Activations, data actions, operations |

**Org requirement:** A Data 360–enabled Salesforce org (not a standard Developer Edition without Data 360).

---

## Quick start for stakeholders

1. Read `02-Business/BRD-Cloud-Kicks-Data-360-Foundation.md`
2. Open `03-Presentation/CKD360-Stakeholder-Deck.html` in a browser
3. Plan sprints with `01-Agile/Work-Items-by-Role.md`
4. Engineers follow `05-Functional-Technical/` + `04-Procedures/`
5. Release managers follow `06-Deployment/Gearset-DataKit-Deployment-Guide.md`

---

## Security note

Do **not** commit org credentials, Data 360 connector secrets, Marketing Cloud tokens, or Gearset API keys.
