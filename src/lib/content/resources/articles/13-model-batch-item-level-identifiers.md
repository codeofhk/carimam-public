---
title: "Model vs Batch vs Item-Level Digital Product Passports for Fashion"
slug: "/resources/model-batch-item-level-textile-dpp/"
seo_title: "Model vs Batch vs Item-Level DPP: Fashion Guide"
meta_description: "Understand model-, batch- and item-level Digital Product Passports, with apparel examples and guidance for product identity and data design."
primary_keyword: "model batch item level digital product passport"
secondary_keywords: "textile DPP product identifier; item-level traceability fashion; batch traceability clothing; DPP granularity"
last_reviewed: "2026-10-11"
content_type: "resource_article"
---

# Model vs Batch vs Item-Level Digital Product Passports for Fashion

A Digital Product Passport (DPP) can be associated with a product model, a production batch or an individual item. **Model-level data describes a product design; batch-level data distinguishes a particular production group; item-level data identifies one physical unit.** The best level depends on the use case, data systems, cost and applicable legal requirements.

For textile apparel, do not assume that the most granular option is always required or best. The European Commission’s textile-specific delegated act is expected to define relevant information and technical requirements; its current timeline lists Q4 2027 as the planned adoption period. Verify the [official status](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/textile-apparel_en) before turning a technical design choice into a legal claim.

## The three levels explained

| Level | What it identifies | Apparel example | Benefits | Trade-offs |
|---|---|---|---|---|
| Model | A defined design/model and shared characteristics | A crew-neck T-shirt style with a defined material specification | Lower data and tagging complexity; shared attributes are easier to manage | May not distinguish production-lot differences or a specific unit’s history |
| Batch | A defined production lot sharing relevant attributes | A run of shirts made with a particular fabric lot and dye batch | Better production traceability without serialising every garment | Requires consistent lot IDs and links across factory records |
| Item | One uniquely identified physical unit | One jacket with its own persistent serial identity | Enables individual repair, resale, return and lifecycle workflows | Higher identifier, tagging, event-management and integration costs |

These are conceptual distinctions. The final legal act may define required granularity and how variants are handled. Do not invent a legal interpretation from the table.

## Model level: manage shared attributes carefully

Model-level records often contain product description, intended use, design information, care instructions and an approved bill-of-materials baseline. Yet information that seems stable may differ by market, colour, material variant, factory or production run. The data model must define inheritance and exceptions instead of assuming all variants are identical.

For example, one “classic T-shirt” may have several colours and fabric blends. If a black variant uses a different blend from a white variant, the passport must not display one composition as if it applied to both. Variant logic is a core design decision.

## Batch level: connect information to production lots

Batch identity is valuable when evidence relates to a production lot, such as yarn or fabric lot, dye batch, finishing process, factory order or quality record. It can improve traceability without assigning a serial to every garment. It only works when upstream records capture the batch reference and preserve it as materials are transformed, split or merged.

A garment may contain multiple components from different lots: main fabric, lining, thread, buttons, zippers and labels. Decide which components need separate traceability and how their relationships are represented. Match the data detail to the claim or operational purpose; collecting information that cannot be maintained is not a sustainable strategy.

## Item level: support specific-unit use cases

An item-level identifier may enable resale, warranty, repair, returns, rental, refurbishment or authentication workflows. It can also distinguish identical garments. But serialisation adds work: identifier issuance, tag application, scanning, duplicate detection, returns handling and long-term link management.

Do not implement item-level identity only because it sounds more advanced. Test whether a downstream actor will use it and whether your organisation can reliably maintain the data throughout the product’s life.

## Design the identity hierarchy before printing labels

1. Define the object being identified: model, variant, batch, item or a linked hierarchy.
2. Identify the system of record for each identifier and attribute.
3. Define how records inherit shared fields and how exceptions are handled.
4. Link supplier, material and production evidence to the correct level.
5. Decide how corrections, product changes and withdrawals are recorded.
6. Test the identifier with the carrier, resolver, e-commerce and warehouse systems.
7. Document data export and how identity remains usable if a platform changes.

The [GS1 Digital Link standard](https://ref.gs1.org/standards/digital-link/) can help represent GS1 identifiers in web addresses. The correct identifier and qualifiers depend on the object being identified and the applicable rules.

## Practical example

Imagine a run of 10,000 hoodies. Care details may be shared at model level, while the factory order and fabric lot are batch-specific. A consumer product page may need the model and variant. A quality investigation may need batch data. A resale programme tracking individual returns may justify item-level identity. One implementation can connect all three levels instead of forcing every field into a single record.

## Common mistakes

- Generating a serial number for every garment without a business need or maintained event data.
- Inheriting composition across variants that do not share the same materials.
- Recording a lot number that factory systems do not reliably maintain.
- Assuming an item-level tag proves authenticity without backend checks.
- Printing identifiers before the URL and system-of-record strategy has been tested.

## Frequently asked questions

### Is item-level DPP always better?
No. It is more specific but brings extra tagging, scanning and governance work. Choose it when the use case justifies that complexity.

### Does the textile law already specify the level for every garment?
Check the final textile delegated act and related measures for the applicable definitions and requirements.

### Can one passport architecture combine all three levels?
Yes, records can be related across levels if identifiers, inheritance, access and version controls are explicit.

### What is the biggest risk?
Choosing a granularity level that is disconnected from supplier and factory records, leaving identifiers unsupported by credible evidence.

Continue with the [sample T-shirt passport](/resources/example-tshirt-digital-product-passport/), [GS1 Digital Link guide](/resources/gs1-digital-link-textile-dpp/) and [integration guide](/resources/dpp-plm-erp-pim-integration/).

## Frequently asked questions

### Is item-level DPP always better?

No. It enables specific-unit workflows but increases tagging, scanning and data-management complexity.

### Does textile law specify granularity for every garment?

Check the final delegated act and associated technical requirements once adopted.

### Can model, batch and item records be combined?

Yes, where identifier relationships, inheritance and access controls are defined clearly.

## Sources and further reading

- [European Commission — Textile Apparel and the Digital Product Passport](https://single-market-economy.ec.europa.eu/single-market/digital-product-passport/textile-apparel_en)
- [Regulation (EU) 2024/1781 — Ecodesign for Sustainable Products Regulation](https://eur-lex.europa.eu/eli/reg/2024/1781/oj/eng)
- [GS1 Digital Link — Standard and URI syntax](https://ref.gs1.org/standards/digital-link/)

## Publishing note

This article is general informational content, not legal advice. Re-check the linked primary sources before publication, especially regulatory timelines and standards versions. Add a named author and qualified reviewer. Replace any sample or product placeholder with verifiable information about your software. Do not represent illustrative scenarios as actual customer deployments.
