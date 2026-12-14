# CKD360 Agile Work Items by Role

**Epic:** EPIC-CKD360-001 — Cloud Kicks Data 360 Foundation  
**Program:** Unlock Your Data with Data 360 (Trail / Data 360 Consultant exam aligned)  
**Cadence:** 2-week sprints | **DoD:** Peer review + Data Explorer validation + promote via data kit/Gearset + BA sign-off

**Story points:** 1 / 2 / 3 / 5 / 8 / 13

---

## Role legend

| Code | Role | Focus |
|------|------|--------|
| ADM | Data 360 / Salesforce Admin | Setup, users, permsets, feature toggles, troubleshooting |
| DEV | Data / Platform Developer | Transforms, SQL insights, packaging metadata, automation |
| SEC | Security / Privacy | Consent, data spaces, ethical use, connector scopes |
| ARCH | Solution Architect | Target model, IR strategy, activation architecture |
| MGR | Delivery / Product Manager | Scope, UAT, adoption, certification study plan |
| INT | Integration | Connectors, streams, file drops, activation targets |

---

## 1. Admin work items (ADM)

| ID | Title | Type | Sprint | Points | Priority | Acceptance criteria |
|----|-------|------|--------|--------|----------|---------------------|
| ADM-01 | Provision / enable Data 360 in build org | Story | 0 | 5 | P0 | Data 360 app + Setup gear available |
| ADM-02 | Create users; assign Data 360 Architect / User permsets | Story | 0 | 3 | P0 | Personas can open required tabs |
| ADM-03 | Configure Data 360 Setup connectors prerequisites | Story | 1 | 5 | P0 | CRM connector ready for streams |
| ADM-04 | Define default data space (+ optional brand space) | Story | 1 | 3 | P0 | Spaces documented; objects assigned |
| ADM-05 | Monitor stream health & refresh schedules | Task | 2 | 2 | P0 | Runbook + alert owners |
| ADM-06 | Profile Explorer sampling routine for IR QA | Story | 3 | 3 | P0 | Weekly sample log template |
| ADM-07 | Packaging: create DevOps data kit skeleton | Story | 4 | 5 | P0 | Kit includes streams/mappings/IR/segments stubs |
| ADM-08 | Evaluate AgentExchange Data 360 solutions | Spike | 5 | 3 | P2 | Go/no-go note |
| ADM-09 | Admin troubleshooting checklist (ingest/IR/activation) | Task | 4 | 2 | P1 | In Procedures |
| ADM-10 | Trail special org vs production license plan | Spike | 0 | 2 | P0 | Decision recorded |

---

## 2. Development work items (DEV)

| ID | Title | Type | Sprint | Points | Priority | Acceptance criteria |
|----|-------|------|--------|--------|----------|---------------------|
| DEV-01 | Streaming data transform for email/phone normalize | Story | 2 | 5 | P0 | Keys cleaned before IR |
| DEV-02 | Batch data transform for historical commerce orders | Story | 2 | 8 | P1 | Scheduled; documented |
| DEV-03 | Calculated insight: lifetime order value | Story | 3 | 5 | P0 | Values match sample SQL check |
| DEV-04 | Streaming / SQL insight for recent engagement | Story | 4 | 5 | P1 | Insight Builder or SQL path documented |
| DEV-05 | Insights Builder visual metric for marketers | Story | 4 | 3 | P1 | Published; shared with Marketing Ops |
| DEV-06 | Data Action: flag hot segment members to CRM | Story | 5 | 8 | P1 | Requirements + test evidence |
| DEV-07 | Package.xml / CLI retrieve notes for data kit | Task | 4 | 3 | P0 | In Deployment guide |
| DEV-08 | Seed / synthetic dataset for UAT (non-PII) | Task | 1 | 3 | P0 | Files in scripts (no real PII) |

---

## 3. Security work items (SEC)

| ID | Title | Type | Sprint | Points | Priority | Acceptance criteria |
|----|-------|------|--------|--------|----------|---------------------|
| SEC-01 | Ethical personalization checklist for Cloud Kicks | Story | 0 | 3 | P0 | Signed by Legal/Marketing |
| SEC-02 | Consent object mapping & segment filters | Story | 3 | 5 | P0 | Activated segments exclude opt-outs |
| SEC-03 | Data space isolation decision (PII boundaries) | ADR | 1 | 3 | P0 | ADR-002 published |
| SEC-04 | Connector least-privilege & secret storage | Story | 1 | 3 | P0 | No secrets in Git |
| SEC-05 | Activation channel compliance review | Task | 4 | 2 | P0 | Channel allowlist |
| SEC-06 | Retention / delete request process with Data 360 | Spike | 5 | 5 | P1 | Process owner named |

---

## 4. Architecture work items (ARCH)

| ID | Title | Type | Sprint | Points | Priority | Acceptance criteria |
|----|-------|------|--------|--------|----------|---------------------|
| ARCH-01 | Customer 360 DMO target model for MVP entities | Story | 0 | 5 | P0 | ERD in `07-Assets` |
| ARCH-02 | Identity resolution strategy (match + reconciliation) | Story | 1 | 5 | P0 | Ruleset design approved |
| ARCH-03 | Second ruleset A/B test plan | Story | 3 | 3 | P1 | Compare consolidation rates |
| ARCH-04 | Activation architecture (targets, related attributes) | Story | 3 | 5 | P0 | Sequence diagram approved |
| ARCH-05 | Agentforce + Data 360 context boundary | Spike | 5 | 5 | P1 | Pilot use case defined |
| ARCH-06 | Transform strategy: streaming vs batch | ADR | 2 | 2 | P0 | ADR-001 published |

---

## 5. Manager / delivery work items (MGR)

| ID | Title | Type | Sprint | Points | Priority | Acceptance criteria |
|----|-------|------|--------|--------|----------|---------------------|
| MGR-01 | Milestone plan aligned to 6 trail sections | Story | 0 | 3 | P0 | In Sprint-Plan.md |
| MGR-02 | Stakeholder deck walkthrough | Task | 0 | 2 | P0 | Feedback logged |
| MGR-03 | UAT scripts: ingest → IR → segment → activate | Story | 4 | 5 | P0 | Pass/fail evidence |
| MGR-04 | Marketing Ops + Admin training | Story | 5 | 5 | P0 | Attendance ≥ 80% |
| MGR-05 | Data 360 Consultant exam study map | Task | 0 | 2 | P1 | Linked to trail sections |
| MGR-06 | 30/60/90 adoption metrics review | Task | 6 | 3 | P1 | Vs BRD targets |

---

## 6. Integration work items (INT)

| ID | Title | Type | Sprint | Points | Priority | Acceptance criteria |
|----|-------|------|--------|--------|----------|---------------------|
| INT-01 | CRM Sales/Service bundle data streams | Story | 1 | 8 | P0 | Contacts mapped; Explorer counts OK |
| INT-02 | Map Contact → Individual / Contact Point Email | Story | 1 | 5 | P0 | Mapping sheet complete |
| INT-03 | Secondary source stream (Commerce or file) | Story | 2 | 8 | P0 | Orders/engagement linked |
| INT-04 | DMO relationships (graph; no critical orphans) | Story | 2 | 5 | P0 | Relationships created |
| INT-05 | Activation target (MC Engagement or approved) | Story | 4 | 8 | P0 | Auth configured; test activate |
| INT-06 | Related attributes for activation payload | Story | 4 | 5 | P1 | Attributes arrive in target |
| INT-07 | Timing dependencies / activation troubleshooting guide | Task | 5 | 2 | P1 | In Procedures |

---

## Sprint theme summary

| Sprint | Theme (trail section) |
|--------|------------------------|
| 0 | Core capabilities, ethics, provisioning, model blueprint |
| 1 | Setup, connectors, CRM streams & mapping |
| 2 | Transforms, secondary source, DMO relationships |
| 3 | Identity resolution, insights start, activation design |
| 4 | Segments, activations, data kits, UAT |
| 5 | Data actions, Agentforce pilot, training |
| 6 | Hypercare & adoption metrics |
