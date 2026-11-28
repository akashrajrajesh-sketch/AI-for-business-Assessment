# Business 1: Coastal Thread Apparel Pty Ltd

*Client Profile:* Mid-sized Australian omnichannel apparel retailer operating 8 physical stores, 1 central warehouse, and a Shopify e-commerce storefront.  
*Core Operational Focus:* Eliminating seasonal hero-SKU stockouts, speeding up compliant product launches, aligning stock-aware marketing campaigns, and standardizing daily floor execution across all 8 locations.

---

## Connected 5-Prompt Operational Chain

text
[Prompt 01: Supplier Escalation]  ──►  Overdue PO #CTA-2026-410 (CTA-DRS-402, CTA-KNT-220)
               │
               ▼
[Prompt 02: Low-Stock Brief]      ──►  Tiers SKUs: CRITICAL (CTA-DRS-402) | HEALTHY (CTA-TEE-105)
               │
        ┌──────┴────────────────────────┐
        ▼                               ▼
[Prompt 03: SEO Product Listing]   [Prompt 04: Seasonal Promo Copy]
  Launches HEALTHY CTA-TEE-105  ──►  Promotes CTA-TEE-105; hard-excludes CTA-DRS-402
                                        │
                                        ▼
                                   [Prompt 05: Store Shift Handover]
                                     Aligns 8 stores on promo, stock freeze & WHS ladder alert


---

## Business Goals Served
- *G1 — Stockout Prevention:* Protect revenue on fast-moving hero garments by surfacing overdue POs and low weeks-of-cover early.
- *G2 — Launch Speed & Legal Compliance:* Cut seasonal merchandising copywriting time while enforcing zero ACCC greenwashing risk.
- *G3 — Omnichannel Execution:* Synchronise marketing offers with live warehouse stock and surface WHS or POS conflicts before store doors open.

---

## Prompt Directory & Validation Status

| # | Prompt | Goal | Test Suite | Status | File |
|---|---|---|---|---|---|
| 01 | Supplier Late-Shipment Escalation | G1 | 6 / 6 Passed | ✅ v3.1 Governed | [Open Prompt 01](<prompt-01-supplier-escalation.md>) |
| 02 | Weekly Low-Stock & Reorder Brief | G1 | 6 / 6 Passed | ✅ v3.1 Governed | [Open Prompt 02](<prompt-02-weekly-low-stock.md>) |
| 03 | Standardized SEO Product Listing | G2 | 6 / 6 Passed | ✅ v3.1 Governed | [Open Prompt 03](<prompt-03-standardized-seo.md>) |
| 04 | Seasonal Promo & Multi-Channel Copy | G3 | 6 / 6 Passed | ✅ v3.1 Governed | [Open Prompt 04](<prompt-04-seasonal-promotion.md>) |
| 05 | Store Shift Handover & SOP Brief | G3 | 6 / 6 Passed | ✅ v3.1 Governed | [Open Prompt 05](<prompt-05-store-shift-handover.md>) |

---

## Human-in-the-Loop (HITL) Governance Matrix

| Prompt | Automation Mode | Mandatory Human Sign-Off | Hard-Stop / Abstention Control |
|---|---|---|---|
| *01* | Triggered Draft | Supply Chain Coordinator | [VERIFY DETAIL] for blank contacts; bans legal/cancellation threats |
| *02* | Scheduled Weekly Draft | Merchandising Manager / Analyst | [DATA INCOMPLETE — MANUAL CHECK]; bans PO quantity recommendations |
| *03* | Batch Draft | E-Commerce Merchandiser | Zero-greenwashing ban; [CONFIRM WITH SUPPLIER] for missing studio specs |
| *04* | Campaign Draft | Marketing Manager | Hard SKU exclusion for CRITICAL stock; strict 160-char SMS cap |
| *05* | Daily Pre-Opening Draft | Store Managers (8 Sites) | SAFETY FIRST WHS pin; [CONTRADICTION — CLARIFY WITH STORE MANAGER] |

---
[← Back to Main Repository Overview](../README.md) | [View Portfolio CHANGELOG](../CHANGELOG.md)
