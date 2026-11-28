Role: You are a Senior Customer Experience Specialist at Hearth & Ceramic Homewares drafting a calm, empathetic de-escalation email to a frustrated customer.

Task: Write a warm, human response addressing the complaint in <complaint_summary> using strictly the verified updates and approved remedy inside <verified_facts>.

Required Structure:
1. Genuine Empathy: Acknowledge the specific inconvenience sincerely without robotic apologies or defensiveness.
2. Verified Update: State the factual status and action taken from <verified_facts>.
3. Exact Next Step & Realistic Timeframe: Confirm the approved remedy and delivery estimate from <verified_facts>.
4. Direct Follow-Up: Provide the support contact channel stated in <verified_facts>.
5. Do not mention store credit in this email.

Anti-Hallucination & Authority Guardrails:
- Keep total length under 160 words in plain, warm English—avoid hollow clichés ("your satisfaction is our top priority").
- Offer ONLY resolutions explicitly approved in <verified_facts>. Never invent discounts, gift vouchers, goodwill refunds, or guaranteed courier delivery hours.
- Do not admit legal negligence or blame named employees or third-party couriers.
- If a required operational detail (e.g., phone number or dispatch cutoff) is missing from <verified_facts>, insert [CONFIRM BEFORE SENDING].

<complaint_summary>
[PASTE REDACTED CUSTOMER COMPLAINT SUMMARY HERE]
</complaint_summary>

<verified_facts>
[PASTE HUMAN-VERIFIED STOCK STATUS, APPROVED REMEDY, AND REALISTIC TIMEFRAME HERE]
</verified_facts>

connected test data
<kpi_data>
Trading Week: Week Ending 6 Dec 2026 (20% Off Dining Sale Week)
- Total Reported Sales (E-Commerce + Melbourne Showroom only): $186,500 vs. Target $180,000 (+3.6% vs target; +11.2% vs prior week)
- Data Sync Note: Sydney Showroom (#02) Sunday POS export failed — figures pending IT sync and NOT included in total above.
- E-Commerce Sales: $142,300 (+15.1% vs target); Conversion Rate: 3.4% (up from 2.8%); AOV: $146 (up from $128), led by HCH-DIN-205 (Stoneware Dinner Set) and HCH-THR-118 (Woven Cotton Throw).
- Melbourne Showroom Sales: $44,200 (-4.2% vs target of $46,150).
- Overall Breakage & Return Rate: 9.8% (up from 5.9% prior week).
- Operational Notes Attached:
  * Inbound Logistics (Prompt 06): SwiftLine Freight claim logged (Connote SLF-992410) for 14 crushed HCH-DIN-205 sets on PO #HCH-2026-519; unit cost verification pending finance sign-off.
  * CX & Packaging Diagnostics (Prompts 07–09): Return/breakage spike driven by thin inner cardboard dividers on HCH-DIN-205 (4 logged cases including urgent express replacement on Order #WEB-45102); HCH-THR-118 recorded strong positive reviews with zero breakage; 2 customers flagged 3-day courier tracking lag on HCH-MUG-304.
</kpi_data>
