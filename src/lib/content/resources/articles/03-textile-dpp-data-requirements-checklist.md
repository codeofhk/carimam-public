---
title: "What Data Goes Into a Textile Digital Product Passport? A Practical Checklist"
slug: /resources/textile-dpp-data-requirements/
seo_title: "Textile DPP Data Requirements: Fields & Checklist"
meta_description: "Use this practical textile DPP data checklist to map product identity, fibre composition, origin, supplier evidence, care and circularity information—without confusing preparation fields with final law."
primary_keyword: textile DPP data requirements
secondary_keywords: textile digital product passport data; DPP data fields; garment traceability data; textile DPP checklist
search_intent: Informational / implementation
last_regulatory_review: 2026-10-11
---

# What Data Goes Into a Textile Digital Product Passport? A Practical Checklist

**A textile Digital Product Passport data model should connect a product identity with accurate, maintainable information about the product and the parts of its lifecycle that matter to the user and applicable law.** For clothing, planning categories can include product characteristics, fibre composition, origin, relevant economic operators, care and maintenance, circularity information and supporting compliance evidence. The final mandatory textile fields will depend on the applicable rules.

As of 11 October 2026, the European Commission states that the exact information requirements for textile apparel will be defined through the relevant delegated act and supporting technical specifications. Use this checklist for readiness work, not as a final legal declaration. [Official Commission guidance](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/textile-apparel_en)

## Start with a data dictionary—not a QR code

Before selecting a carrier or designing a consumer page, create a data dictionary. For each field, define its meaning, format, source, owner, evidence, update frequency, access level, validation rule and legal status. Without these definitions, different suppliers may submit values that look similar but mean different things.

Use these statuses:

- **Existing obligation:** already required by another applicable rule or contract.
- **Final DPP requirement:** add only when confirmed by the final relevant delegated act or other applicable legislation.
- **Preparation / candidate field:** useful to assess now, but not to describe as definitively mandatory.
- **Voluntary business information:** added for customer service, circularity or commercial purposes.

## Textile DPP planning checklist

| Data category | Illustrative fields | Likely source or owner | Evidence / quality check |
|---|---|---|---|
| Product identity | Brand, style, model, SKU, product identifier | Product team / PLM / PIM | Unique, stable, mapped to the physical product |
| Product characteristics | Product type, size range, colour, construction | Product development / PIM | Controlled vocabulary and current version |
| Fibre composition | Fibre names and percentages | Product team, fabric mill, lab or supplier | Reconcile with label and relevant records; track changes |
| Material/component data | Fabric, lining, thread, trims, components | BOM / PLM / sourcing | Link each component to a source and bill-of-material version |
| Origin and production | Relevant origin and processing locations | Sourcing / supplier records | Define which stage each location represents; don't overstate provenance |
| Economic operators | Relevant manufacturer, importer or other operators | Legal / compliance / master data | Verify legal names, addresses and role definitions |
| Use and care | Washing, drying, ironing, repair guidance | Technical / care-label team | Validate against actual composition and construction |
| Durability / repair | Repair methods, parts or service availability, where relevant | Product engineering / service team | Confirm services exist and instructions fit the garment |
| Circularity and end of life | Reuse, resale, fibre separation, recycling or disposal guidance | Sustainability / product experts | Avoid universal recycling claims where local systems vary |
| Environmental metrics | Carbon or other impact data, if included | LCA / sustainability / supplier | Record methodology, boundary, date, assumptions and verifier |
| Certifications / claims | Certificate reference, scope, issuer, validity | Sourcing / sustainability | Verify scope, expiry, product and facility association |
| Compliance documents | Relevant declarations or documentation | Compliance / legal | Version-controlled, access-restricted where needed |
| Data governance | Owner, evidence URL/reference, timestamp, status | Data steward / DPP platform | Required fields populated; change history retained |

The Commission identifies product identification, fibre composition, use and care, circularity/end-of-life, origin and economic operator information as possible areas for textile DPP information. Existing textile fibre labelling rules are described in [Regulation (EU) No 1007/2011](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32011R1007). Do not infer that every item in the table above is compulsory in the future textile DPP.

## How to record evidence, not just values

A value without context can be difficult to validate. For a material statement such as “contains 30% recycled polyester,” capture at minimum:

- the exact claim and the product/material scope it applies to;
- the source organisation and date provided;
- the supporting document, transaction record or test, where available;
- the applicable method, standard or chain-of-custody basis, where relevant;
- the period of validity and the responsible reviewer;
- whether the data is supplier-declared, document-checked, independently verified or still unconfirmed.

Do not describe a source as independently verified unless the verification actually occurred and its scope supports the claim. Where a data point is missing, show it as missing or under review; don't fill gaps with assumptions.

## Public, partner and restricted data

Not all data necessarily belongs on a consumer-facing page. Design access groups based on the law, contractual duties, commercial sensitivity and the needs of each audience. For example, consumers may need accessible care instructions; a recycler may need specific material information; suppliers may need to exchange records; and competent authorities may have access to prescribed compliance information. The final textile rules will determine relevant legal access requirements.

Keep access-control decisions documented. Ask vendors whether permissions can be configured at field, document, role or record level, and how access is logged. Don't promise that a DPP is “fully transparent” if meaningful parts are restricted.

## Data completeness score

For internal project management, calculate completeness for a defined set of fields:

**Completeness (%) = populated and validated applicable fields ÷ total applicable fields × 100**

This is an internal readiness metric, not a legal compliance score. A record can be 100% complete against a draft checklist and still fail final requirements if the schema or evidence standard changes. Report completeness by field category and confidence level, not just as a single percentage.

## Five data-readiness questions

1. Can we identify the authoritative source for every field?
2. Can we link the field to its evidence and the product/BOM version it applies to?
3. Who approves changes and resolves conflicting supplier submissions?
4. Can we identify information that must not be public?
5. Can the data be exported in a usable format if we change software vendors?

## Frequently asked questions

### What data is mandatory in a textile DPP?

The final mandatory textile fields will be set by the applicable delegated act and supporting specifications. The Commission's current page lists possible information areas but does not make this planning checklist a definitive legal schema.

### Is fibre composition already regulated?

Yes, textile fibre names and related labelling and marking requirements are addressed by Regulation (EU) No 1007/2011. Check the exact obligations for the product in question; don't assume those obligations are replaced by a DPP.

### Should every supplier document be shown to consumers?

No. Access should be designed for the intended users and applicable rules. Some evidence may need to be shared with an authorised party rather than published openly.

### How do we handle missing data?

Record the gap, owner, reason, risk and planned resolution. Don't invent values or imply a claim is verified if its evidence is incomplete.

### How often should data be updated?

Set update triggers based on the field—for example, a change to composition, supplier, certificate validity, care instruction or product specification. The final legal rules may prescribe additional requirements.

## Suggested CTA

Offer a downloadable spreadsheet with the fields above, editable columns for source, owner, evidence and confidence, and a separate tab for the final legal mapping when available. Connect the download to your DPP data-management product only if the product actually supports that workflow.

## Sources

- [European Commission — Textile apparel and DPP](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/textile-apparel_en)
- [Regulation (EU) 2024/1781 — ESPR](https://eur-lex.europa.eu/eli/reg/2024/1781/oj/eng)
- [Regulation (EU) No 1007/2011 — textile fibre names and labelling](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32011R1007)
- [GS1 — Digital Link](https://www.gs1.org/standards/gs1-digital-link)
