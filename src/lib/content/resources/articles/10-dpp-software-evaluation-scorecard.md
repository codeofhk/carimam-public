---
title: "How to Choose Digital Product Passport Software: A 15-Question Vendor Scorecard"
slug: /resources/dpp-software-evaluation-scorecard/
seo_title: "DPP Software Vendor Checklist: 15 Questions to Ask"
meta_description: "Use this DPP vendor checklist to compare textile passport providers on data, suppliers, standards, integrations, security, portability, services and total cost."
primary_keyword: DPP software comparison
secondary_keywords: DPP vendor checklist; textile DPP software selection; digital product passport RFP; compare DPP providers
search_intent: Commercial investigation
last_regulatory_review: 2026-10-11
---

# How to Choose Digital Product Passport Software: A 15-Question Vendor Scorecard

**Choose Digital Product Passport software by testing a real end-to-end workflow—not by comparing feature lists alone.** A fashion brand should be able to understand where product data comes from, how supplier evidence is validated, how records are published and updated, who can access restricted information, and how the data can be exported if the business changes providers.

The EU's ESPR framework is in place, while textile-specific DPP requirements are still being developed. As of 11 October 2026, the European Commission lists Q4 2027 as the planned adoption date for the textiles delegated act. A vendor evaluation should therefore test both current capability and how the provider will manage future requirement changes. [Official textile DPP status](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/textile-apparel_en)

## The 15 questions every vendor should answer

### Data and product identity

**1. How does the system represent products, variants, materials, batches and individual items?**

Ask the vendor to demonstrate relationships among product records, bills of materials, source materials and any relevant identifier levels. Check that a shared model does not accidentally cause one variant's data to appear on another variant's passport.

**2. Can we define and revise data fields without rebuilding the platform?**

Ask how fields are versioned, how validation rules change and how historic records are preserved. Ask for an example of modifying a data model and migrating existing records.

**3. Which standards and identifiers does it support today?**

Request exact standards, versions and integration details—not just “standards-based” marketing language. If evaluating GS1 Digital Link, ask for a demonstration of how identifiers are structured, resolved and maintained. [GS1 Digital Link](https://www.gs1.org/standards/gs1-digital-link)

### Supplier data and evidence

**4. How do suppliers submit data and supporting records?**

Test invitations, forms, uploads, reminders, multilingual support, bulk entry, correction workflows and supplier access management.

**5. How does the platform distinguish declared, checked and independently verified data?**

Ask whether each field can retain its source, evidence reference, timestamp, reviewer and status. Verify that the UI does not label a claim “verified” without the relevant validation process.

**6. What happens when data conflicts, is missing or expires?**

Ask for the escalation workflow, notification rules, owner assignment, record status and impact on published pages.

### Integration and operations

**7. How does the platform connect to our PLM, ERP, PIM, ecommerce and document systems?**

Ask for supported connectors, API documentation, data mapping, error handling, synchronisation frequency, monitoring and costs. Request a diagram for your systems, not a generic diagram from a different customer.

**8. Can we publish public pages and restrict sensitive data for other audiences?**

Test consumer, supplier, brand, service-provider and authorised-user roles. Check field- and document-level permissions where needed, and ask how access is audited.

**9. What remains available if a vendor contract ends?**

Ask for a sample export of records, data dictionaries, document references, identifiers, relationships and change history. Clarify who controls the domain and URLs, what redirects remain possible, and whether exit assistance costs extra.

### Security, compliance and service

**10. How are data security, backup, recovery and incident response handled?**

Request relevant policies, security evidence, hosting details, retention rules, access controls, incident notification terms and recovery objectives. Evaluate the evidence appropriate to your risk requirements.

**11. How does the provider track changing legal and technical requirements?**

Ask who monitors official updates, how the interpretation is documented, how customers are notified, and whether configuration, migration or support changes incur fees. Require clarity about current functionality versus roadmap promises.

**12. What service levels and implementation support are included?**

Confirm response times, support hours, onboarding, training, implementation roles, change requests and escalation arrangements. Identify which team does the work and how supplier support is handled.

### Commercial fit

**13. What exactly is the pricing unit?**

Ask whether pricing depends on products, SKUs, passports, records, suppliers, users, transactions, storage or API usage. Request cost scenarios for pilot, scale-up and steady state.

**14. What assumptions and exclusions are in the proposal?**

List integrations, data cleanup, translation, verification, tag production, supplier onboarding, security reviews and custom development. Ask for any implementation assumptions that could create additional charges.

**15. Can you demonstrate our scenario using test data?**

Require the vendor to import a garment record, invite a supplier, attach evidence, handle an error, publish the passport, correct a field, restrict information and export the final record. Use the same script for each finalist.

## Suggested scoring model

Score each criterion from 1 to 5 and attach evidence to every score:

- **1 — Not demonstrated:** no evidence or capability not available.
- **2 — Weak:** substantial manual work or unclear roadmap.
- **3 — Adequate:** works with limitations or configuration.
- **4 — Strong:** demonstrated, documented capability for your use case.
- **5 — Excellent fit:** demonstrated, scalable workflow with clear ownership, documentation and low operational friction.

Suggested weighting (edit it to fit your risk profile):

| Category | Weight |
|---|---:|
| Product data and identity | 15% |
| Supplier onboarding and evidence | 15% |
| Integrations and interoperability | 15% |
| Data ownership, export and exit | 15% |
| Regulatory change management | 10% |
| Security and access controls | 10% |
| User experience | 5% |
| Implementation and support | 5% |
| Total cost of ownership | 10% |
| **Total** | **100%** |

Calculate weighted score as **criterion rating ÷ 5 × weight**, then add weighted scores. A high total should not override a disqualifying weakness in security, legal requirements, data portability or critical integrations. Define pass/fail criteria before vendors present demos.

## Example RFP evidence checklist

Ask each provider for:

- product architecture and supported data model;
- standards and identifier documentation, including versions;
- sample supplier questionnaire and data dictionary;
- sample published passport and restricted-data workflow;
- API and integration documentation;
- data export sample and exit policy;
- security and continuity documentation;
- implementation plan, responsibilities and assumptions;
- itemised pricing for agreed scenarios;
- references or case studies relevant to your product category and project scale.

Where a vendor shares a customer case study, distinguish the vendor's own account from independently validated results. Ask whether the use case, scope and deployment scale are comparable with your business.

## Red flags

- “Guaranteed compliance” without a precise mapping to applicable final requirements.
- A demo that shows only a consumer webpage, not the underlying data and update workflow.
- No field-level source or evidence status.
- Unclear data ownership, limited export, or passport links that depend entirely on a proprietary closed format.
- Hidden fees around supplier onboarding, APIs, custom development, storage or exit.
- Roadmap features described as if they already exist.

## Frequently asked questions

### How many DPP vendors should we evaluate?

Choose a manageable shortlist that covers your most important implementation approaches, then put all finalists through the same use case. The right number depends on project size and procurement process; avoid a long list that cannot be evaluated consistently.

### Should price or compliance fit get the highest weight?

Set non-negotiable pass/fail checks first, then score capabilities and cost. A low price cannot compensate for a critical data, security, interoperability or contractual gap.

### What makes a good proof of concept?

It uses representative product and supplier data, tests data errors and updates, includes permissions and export, and has clear success criteria. A visual prototype using manually prepared data alone is not enough to test operational readiness.

### Should vendors guarantee future textile DPP requirements?

They should explain how they monitor changes, update the platform and support customers. No broad promise should replace review of the final laws and contract terms.

### Can we use this scorecard across industries?

Yes, as a foundation. Adapt product data, evidence, standards, access and lifecycle criteria to the actual product group and applicable rules.

## Suggested CTA

Make this scorecard downloadable as an editable spreadsheet and offer a short guide on running a vendor proof of concept. Use it to show how your own software responds to the same 15 questions; do not score competitors without comparable evidence.

## Sources

- [European Commission — Textile apparel and DPP](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/textile-apparel_en)
- [Regulation (EU) 2024/1781 — ESPR](https://eur-lex.europa.eu/eli/reg/2024/1781/oj/eng)
- [GS1 — Digital Link](https://www.gs1.org/standards/gs1-digital-link)
