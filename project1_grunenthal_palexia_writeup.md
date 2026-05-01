# Palexia (Tapentadol 50/75/100mg IR) Moderate-to-Severe Acute Pain — SPC Analytics
**Employer:** Grünenthal Canada | **Role:** Healthcare IT / Data Analytics
**Product:** Palexia (Tapentadol IR 50mg, 75mg, 100mg immediate-release tablets) — centrally-acting analgesic with dual MOR agonism and NRI mechanism for moderate-to-severe acute pain

## Business Context
Palexia (tapentadol IR) is Grünenthal's flagship analgesic, offering a novel dual mechanism of action combining mu-opioid receptor (MOR) agonism with norepinephrine reuptake inhibition (NRI). Compared to traditional opioids, tapentadol's NRI component reduces the opioid burden needed for analgesia, potentially improving the tolerability profile. Grünenthal Canada markets Palexia for moderate-to-severe acute pain management. Tracking active patient volumes and Numeric Rating Scale (NRS) pain response rates (defined as NRS ≤3 at 48 hours) enables Grünenthal's Medical Affairs team to monitor analgesic adoption and clinical effectiveness across pain clinic, emergency medicine, and post-surgical settings.

## Analytic Approach
Applied SPC using an XmR chart for active patient counts and a p-chart for NRS pain response rates across 24 months.

**XmR Chart — Active Patients:**
- Centre line (mean): 84.2 patients/month
- Control limits via moving range: UCL and LCL at ±3σ (σ = MR̄/1.128)
- OOC signals at months 4, 13, and 21

**p-Chart — NRS Pain Response Rate:**
- Baseline proportion: p̄ = 0.724 (72.4% NRS responders), n = 100 evaluable patients/month
- σ_p = √(p̄(1−p̄)/n); UCL/LCL at p̄ ± 3σ_p
- OOC events at months 5, 14, and 22

## Key Findings
- Month 4 patient volume surge correlates with Health Canada CDSA tapentadol scheduling review, CADTH positioning, and Canadian Pain Society/CPS acute pain guideline endorsement of dual-mechanism analgesics over single-mechanism opioids
- Month 13 volume drop reflects COVID-19 elective surgery deferrals, pain clinic closures, and opioid prescribing caution during pandemic
- Month 21 recovery driven by post-COVID elective surgical backlog, ERAS protocol integration, and pain specialist re-activation
- NRS response rate OOC events provide pain medicine teams with signals for patient-level dosing optimization and adverse event monitoring
- SPC dashboard supports Grünenthal field and Medical Affairs teams in quantifying Palexia's clinical performance advantage

## Tools & Methods
Python (NumPy, Matplotlib), XmR control chart, p-chart, SPC methodology, seed 272
