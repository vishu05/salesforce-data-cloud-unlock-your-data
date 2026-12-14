# DMO Mapping Workbook — CKD360 MVP

Use this sheet during Connect & Model. Replace sample source fields with your org’s API names.

---

## Individual

| Source object | Source field | DMO | DMO field | Notes |
|---------------|--------------|-----|-----------|-------|
| Contact | Id | Individual | Source Record Id / Party Id | Required key |
| Contact | FirstName | Individual | First Name | |
| Contact | LastName | Individual | Last Name | Match input |
| Contact | Email | Contact Point Email | Email Address | Normalize via transform |

## Contact Point Email

| Source | Field | Target | Notes |
|--------|-------|--------|-------|
| Contact | Email | Email Address | Primary |
| Contact | HasOptedOutOfEmail | Consent / Engagement preference | Enforce in segments |

## Sales Order (commerce / file)

| Source | Field | Target DMO field | Notes |
|--------|-------|------------------|-------|
| Order | OrderNumber | Order Id | |
| Order | OrderDate | Order Date | Segment window |
| Order | ProductCategory | Product Category | Running / etc. |
| Order | Amount | Amount | LTV insight |
| Order | ContactKey | Individual link | Relationship |

## Identity keys (pre-IR)

| Key | Transform | Purpose |
|-----|-----------|---------|
| Email | Lowercase / trim / normalize | Match |
| Phone | E.164 normalize | Future match |
| Name | Trim | Fuzzy name |

---

## Relationship checklist

- [ ] Individual → Contact Point Email  
- [ ] Individual → Contact Point Phone  
- [ ] Individual → Sales Order  
- [ ] Unified Individual → source Individuals (post-IR)  
