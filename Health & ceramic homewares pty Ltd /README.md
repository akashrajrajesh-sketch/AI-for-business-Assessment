# Business 2: Hearth & Ceramic Homewares Pty Ltd

*Client Profile:* Online-first Australian fragile homewares retailer operating an e-commerce store, 1 central warehouse, and 2 physical showrooms (Melbourne & Sydney).  
*Core Operational Focus:* Protecting margins on high-breakage ceramic goods through rapid carrier claim lodgement, Australian Consumer Law (ACL)-compliant return triage, disciplined customer de-escalation, and transparent executive KPI reporting.

---

## Connected 5-Prompt Operational Chain

text
[Prompt 06: Inbound Freight Claim Log] ──► Logs 14 crushed HCH-DIN-205 sets (SLF-992410) & thin dividers
                    │
                    ▼
[Prompt 07: Return Eligibility Triage] ──► Traps broken sale Order #WEB-45102 (ACL HARD STOP)
                    │
                    ▼
[Prompt 08: Complaint De-Escalation]   ──► Drafts empathetic reply strictly from <verified_facts>
                    │
                    ▼
[Prompt 09: Monthly Review Extractor]  ──► Quantifies HCH-DIN-205 divider flaw with verbatim quotes
                    │
                    ▼
[Prompt 10: Weekly Executive KPI Digest] ► Synthesizes sales, 9.8% breakage & missing Sydney POS sync


---

## Business Goals Served
- *G1 — Breakage Loss Recovery:* Capture complete physical dock evidence inside strict 48–72 hour carrier claim windows without fabricating costs.
- *G2 — Legal & Brand Protection:* Uphold statutory Australian Consumer Law (ACL) guarantees on broken sale items while preventing unauthorised delivery guarantees or vouchers.
- *G3 — Evidence-Based Decision Making:* Turn fragmented reviews and weekly POS/BI tables into plain-English leadership briefs with upfront missing-data transparency.

---

## Prompt Directory & Validation Status

| # | Prompt | Goal | Test Suite | Status | File |
|---|---|---|---|---|---|
| 06 | Damaged-in-Transit & Quality Claim Log | G1 | 6 / 6 Passed | ✅ v3.1 Governed | [Open Prompt 06](<prompt-06-damaged-in-transit.md>) |
| 07 | Return & Exchange Eligibility Triage | G2 | 6 / 6 Passed | ✅ v3.1 Governed | [Open Prompt 07](<prompt-07-return-exchange.md>) |
| 08 | Escalated Complaint De-Escalation Draft | G2 | 6 / 6 Passed | ✅ v3.1 Governed | [Open Prompt 08](<prompt-08-complaint-deescalation.md>) |
| 09 | Monthly Review & Return Theme Extractor | G3 | 6 / 6 Passed | ✅ v3.1 Governed | [Open Prompt 09](<prompt-09-review-theme-extractor.md>) |
| 10 | Weekly Executive KPI Digest | G3 | 6 / 6 Passed | ✅ v3.1 Governed | [Open Prompt 10](<prompt-10-executive-kpi-digest.md>) |

---

## Human-in-the-Loop (HITL) Governance Matrix

| Prompt | Automation Mode | Mandatory Human Sign-Off | Hard-Stop / Abstention Control |
|---|---|---|---|
| *06* | Dock Form-to-Log Draft | Warehouse Ops & Finance | [VERIFY WITH FINANCE — DO NOT ESTIMATE]; separates carrier vs. supplier evidence |
| *07* | Assisted Helpdesk Triage | CX Agents & Senior Specialists | HOLD FOR HUMAN REVIEW on all broken/faulty items (ACL protection); PII scrub |
| *08* | Human-Initiated Draft Only | Senior CX Specialist | Dual XML isolation; bans guaranteed delivery times & unauthorised vouchers |
| *09* | Monthly Batch Synthesis | CX & Quality Lead | Max 15-word verbatim quote rule; bans population extrapolation; [UNCLASSIFIED] flag |
| *10* | Scheduled Monday Draft | Finance / Ops Analyst | [DATA PENDING — EXCLUDED FROM TOTALS] upfront in Headline Verdict; bans forecasts |

---
[← Back to Main Repository Overview](../README.md) | [View Portfolio CHANGELOG](../CHANGELOG.md)
