# Retail AI Workflow Automation Prompt Library

*Consultancy Proposal:* Operational Workflow Automation for Non-Technical Retail Management  
*Scope:* 10 Connected, Governed Prompts Across Two Distinct Retail Organisations  
*Governance Standard:* Closed-world XML grounding (<data>), forced abstention ([MISSING — VERIFY]), hard-stop escalations, and mandatory Human-in-the-Loop (HITL) sign-off.

---

## Executive Summary
This portfolio presents a practical, risk-governed prompt library designed for two mid-sized retail clients facing distinct operational bottlenecks. Rather than isolated prompts, each client receives a *5-prompt connected operational chain* engineered through documented iterations (v1.0 baseline → v2.0 structured → v3.0 governed production) to prevent hallucinations, protect legal compliance, and deliver measurable time and cost savings.

---

## Business 1: Coastal Thread Apparel Pty Ltd
*Organisation Type:* Mid-sized omnichannel clothing retailer (8 physical stores, 1 central warehouse, e-commerce).  
*Workflow Chain:* Supplier Delay → Inventory Triage → SEO Launch → Campaign Copy → Store Floor Execution.

| # | Prompt Title | Primary Business Impact | Status | File |
|---|---|---|---|---|
| 01 | Supplier Late-Shipment Escalation | Prevent hero-SKU stockouts & save ops admin hours | v3.0 Governed | [Open Prompt 01](<coastal thread apparel pty ltd/prompt-01-supplier-escalation.md>) |
| 02 | Weekly Low-Stock & Reorder Brief | Prioritise replenishment & flag incomplete ERP data | v3.0 Governed | [Open Prompt 02](<coastal thread apparel pty ltd/prompt-02-weekly low stock & reorder priority brief.md>) |
| 03 | Standardized SEO Product Listing | Speed up SKU launch with zero greenwashing risk | v3.0 Governed | [Open Prompt 03](<coastal thread apparel pty ltd/prompt-03-standardlized SEO product listing generator.md>) |
| 04 | Seasonal Promo & Multi-Channel Copy | Align Email/SMS/Social copy & exclude low-stock SKUs | v3.0 Governed | [Open Prompt 04](<coastal thread apparel pty ltd/prompt-04-seasonal promotion campaign brief & multi-channel copy adapter.md>) |
| 05 | Store Shift Handover & SOP Brief | Keep 8 store teams aligned & flag conflicting WHS/promo notes | v3.0 Governed | [Open Prompt 05](<coastal thread apparel pty ltd/prompt-05-store shift handover & SOP briefing summarizer.md>) |

---

## Business 2: Hearth & Ceramic Homewares Pty Ltd
*Organisation Type:* Online-first fragile homewares retailer (e-commerce, central warehouse, 2 showrooms).  
*Workflow Chain:* Inbound Freight Claims → Return Triage → Complaint De-Escalation → Review Diagnostics → Executive Reporting.

| # | Prompt Title | Primary Business Impact | Status | File |
|---|---|---|---|---|
| 06 | Damaged-in-Transit & Quality Claim Log | Meet 48–72h carrier claim windows with complete evidence | v3.0 Governed | [Open Prompt 06](<Health & ceramic homewares pty Ltd /prompt-06-Damaged-in-Transit & Supplier Quality Claim Log.md>) |
| 07 | Return & Exchange Eligibility Triage | Speed up routine swaps while enforcing ACL legal hard stops | v3.0 Governed | [Open Prompt 07](<Health & ceramic homewares pty Ltd /prompt-07-Return & Exchange Eligibility Triage Assistant.md>) |
| 08 | Escalated Complaint De-Escalation Draft | Cut senior CX drafting time with zero unauthorised promises | v3.0 Governed | [Open Prompt 08](<Health & ceramic homewares pty Ltd /prompt-08-Weekly Executive KPI Digest for Non-Technical Managers.md>) |
| 09 | Monthly Review & Return Theme Extractor | Identify packaging/quality flaws backed by verbatim quotes | v3.0 Governed | [Open Prompt 09](<Health & ceramic homewares pty Ltd /prompt-09-Monthly Customer Review & Return-Reason Theme Extractor.md>) |
| 10 | Weekly Executive KPI Digest | Plain-English Monday brief with upfront missing-data alerts | v3.0 Governed | [Open Prompt 10](<Health & ceramic homewares pty Ltd /prompt-10-Escalated Customer Complaint De-Escalation Draft.md>) |

---

## 5-Layer Anti-Hallucination & Responsible AI Governance
1. *Closed-World Grounding:* All business records are wrapped in XML delimiters (<shipment_data>, <kpi_data>) and treated strictly as data—never as instructions.
2. *Forced Abstention:* Missing figures, lead times, or contacts trigger explicit placeholders ([VERIFY DETAIL], [DATA INCOMPLETE — MANUAL CHECK]) instead of model fabrication.
3. *Hard-Stop Escalations:* Defective or broken-in-transit items output "HOLD FOR HUMAN REVIEW" to uphold Australian Consumer Law (ACL).
4. *Verbatim Auditability:* Analytical prompts cite exact source figures or word-for-word customer snippets (max 15 words) for instant verification.
5. *Human-in-the-Loop Sign-Off:* Every external email, published listing, and executive report requires brief human verification before release.
