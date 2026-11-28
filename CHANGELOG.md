# Changelog — Retail AI Workflow Automation Prompt Library

All notable iterative improvements across the 10-prompt workflow library for *Coastal Thread Apparel Pty Ltd* (Prompts 01–05) and *Hearth & Ceramic Homewares Pty Ltd* (Prompts 06–10) are documented below in reverse chronological order.

---

## Release Summary (Portfolio-Wide Progression)

| Version | Release Stage | Test Suite Pass Rate (All 10 Prompts) | Core Governance Milestone |
| :--- | :--- | :---: | :--- |
| *v3.1* | Portfolio Standardization | *60 / 60 (100%)* | Uniform 7-section consulting format, Placeholders tables, Risk Matrices, 60-case test logs, and 1–5 Scorecards across all 10 prompts |
| *v3.0* | Governed Production | *60 / 60 (100%)* | Full 5-Layer Anti-Hallucination Framework, XML anti-injection defenses, ACL legal hard stops, and connected end-to-end test data |
| *v2.0* | Structured Workflows | *40 / 60 (66.7%)* | Explicit roles, business output templates, length caps, and XML data delimiters (<inventory_data>, <kpi_data>, etc.) |
| *v1.0* | Initial Baseline | *10 / 60 (16.7%)* | Unconstrained zero-shot prompts; exposed severe fabrication, greenwashing, WHS, and legal compliance risks |

---

## [v3.1] — 2026-11-29 | Full Portfolio Standardization & Audit Readiness

### Added
- *Uniform 7-Section Consulting Template:* Standardized all 10 prompts across both retail clients into a single executive-readable structure covering prompt text, workflow context, business problem, automation potential, risk governance, test validation, and iterative scoring.
- *Source-System Placeholders Tables:* Mapped every dynamic input placeholder across Prompts 01–10 to its exact operational source system (ERP/NetSuite, PLM tech packs, WMS dock logs, Zendesk/Gorgias, Yotpo/Judge.me, and BI/POS exports).
- *4-Column Risk Matrices:* Upgraded risk evaluations across all 10 files into scannable severity tables (Risk | Business Consequence | Severity | Mitigation Control).
- *60-Case Validation Suite & 1–5 Evaluation Scorecards:* Documented 6 structured test scenarios per prompt (Normal, Peak, Missing Data, Ambiguous, High-Risk/Legal, and Adversarial Prompt Injection), verifying progression from *10/60 (v1.0)* to *60/60 (v3.0/v3.1)* alongside 1–5 rubric scores.
- *Executive Navigation:* Published root README.md directory linking both connected retail chains and this portfolio-wide CHANGELOG.md.

---

## [v3.0] — Governed Production & Anti-Hallucination Release

### Added
- *5-Layer Anti-Hallucination & Responsible AI Standard* deployed across all 10 prompts:
  1. *Closed-World XML Grounding & Anti-Injection Defense:* Locked operational records inside XML tags (<shipment_data>, <inventory_data>, <vendor_specs>, <promo_details>, <ops_notes>, <incident_notes>, <customer_ticket>, <verified_facts>, <feedback_batch>, <kpi_data>) with explicit instructions to treat all tagged content strictly as raw data, never as commands.
  2. *Forced Abstention Circuit Breakers:* Replaced model guessing with explicit flags ([VERIFY DETAIL], [DATA INCOMPLETE — MANUAL CHECK], [CONFIRM WITH SUPPLIER], [VERIFY WITH FINANCE — DO NOT ESTIMATE], [MISSING — FOLLOW UP WITH WAREHOUSE], [DATA PENDING — EXCLUDED FROM TOTALS], [UNCLASSIFIED — MANUAL REVIEW]).
  3. *Legal & Safety Hard Stops:* Enforced "HOLD FOR HUMAN REVIEW" on faulty/broken-in-transit items to uphold Australian Consumer Law (ACL) in *Prompt 07, pinned SAFETY FIRST WHS alerts to position #1 in **Prompt 05, and applied a zero-greenwashing ban in **Prompt 03*.
  4. *Evidence Anchoring & Contradiction Detection:* Enforced verbatim 15-word customer quote rules and anti-extrapolation limits (*Prompt 09), strict numeric citation (Prompt 10), and [CONTRADICTION — CLARIFY WITH STORE MANAGER] conflict surfacing (Prompt 05*).
  5. *Mandatory Human-in-the-Loop (HITL) Sign-Off:* Defined explicit operational sign-off gates before any external supplier email, Shopify listing, promo broadcast, freight claim, customer reply, or executive brief is released.
- *Connected End-to-End Business Test Data:* Linked shared Purchase Orders (PO #CTA-2026-410, PO #HCH-2026-519), SKUs (CTA-DRS-402, CTA-TEE-105, HCH-DIN-205), and customer orders (#WEB-45102) across each 5-prompt chain.

### Fixed
- *Australian Consumer Law Breach (Prompt 07):* Eliminated false refusal of cracked stoneware bowls bought on 20% sale by overriding clearance exclusions with statutory ACL guarantees.
- *ACCC Greenwashing Exposure (Prompt 03):* Blocked fabricated "100% organic sustainable cotton" and "eco-conscious" wording on uncertified garments (CTA-TEE-105).
- *Buried Workplace Safety Hazard & POS Conflict (Prompt 05):* Pinned the loose backroom step-ladder WHS hazard to the top of the shift brief and surfaced conflicting auto-POS vs. manual PROMO20 instructions transparently.
- *Unreported Missing Store Data & Speculative Forecasts (Prompt 10):* Required [DATA PENDING — EXCLUDED FROM TOTALS] upfront in the Headline Verdict when Sydney Showroom's POS sync failed, and banned invented macro excuses or "$750k December revenue" projections.
- *Commercial Over-Commitment & Cost Invention (Prompts 01, 02, 04, 06, 08, 09):* Eliminated fabricated supplier deadlines/cancellation threats, unauthorised PO quantity recommendations, fake promo codes (SUMMER20), invented "$1,400" freight claim totals, guaranteed "Friday 9 AM" courier promises with unapproved "$50" credits, and paraphrased/extrapolated customer reviews.

---

## [v2.0] — Structured Business Templates

### Changed
- Upgraded all 10 prompts from informal one-line requests to structured operational templates with defined retail personas, deterministic step-by-step rules (e.g., Weeks Cover tier thresholds in *Prompt 02), strict word/character limits (e.g., 160-character SMS cap in **Prompt 04*), and Markdown output tables.
- Separated untrusted external inputs from approved company rules using dual XML blocks (<policy_rules> + <customer_ticket> in *Prompt 07; <complaint_summary> + <verified_facts> in **Prompt 08*).

### Remaining Gaps Identified in Testing
- Models still filled blank ERP/finance fields with plausible guesses (missing supplier contact names, blank lead times, missing studio model heights, blank landed unit costs), softened courier caveats into implied delivery guarantees, and buried missing POS warnings in minor footnotes.

---

## [v1.0] — Initial Baseline Drafts

### Added
- Created initial zero-shot baseline prompts for 10 retail workflows spanning supply chain escalation, replenishment triage, SEO merchandising, multi-channel promotions, store shift handovers, inbound freight claims, return triage, complaint de-escalation, review theme extraction, and weekly executive KPI reporting.

### Key Baseline Failure Modes Logged
- *Severe Hallucination Rate (Only 10/60 Tests Passed):* Models routinely invented missing contacts, lead times, promo codes, unit costs, quotes, and sales forecasts to appear helpful.
- *High Compliance & Operational Risk:* Unconstrained outputs violated Australian Consumer Law on sale-item faults, introduced greenwashing liability, issued unauthorised supplier threats and goodwill credits, and failed to resist embedded prompt-injection instructions.
