# Versatis (Lidocaine 5% Medicated Plaster) Postherpetic Neuralgia — SPC Analytics
**Employer:** Grünenthal Canada | **Role:** Healthcare IT / Data Analytics
**Product:** Versatis (Lidocaine 700mg/5% Medicated Plaster) — topical analgesic for postherpetic neuralgia (PHN) and localized neuropathic pain

## Business Context
Versatis (lidocaine 5% medicated plaster) provides targeted topical analgesia for postherpetic neuralgia and other localized neuropathic pain conditions. As a non-systemic analgesic, Versatis offers a favourable tolerability profile compared to systemic neuropathic pain agents (gabapentin, pregabalin, duloxetine), particularly in elderly patients with comorbidities. Grünenthal Canada markets Versatis for PHN management. Monitoring active patient volumes and DN4 questionnaire response rates (DN4 score reduction ≥2 points defining neuropathic pain improvement) enables the Medical Affairs team to track topical analgesic adoption in neurology, pain medicine, and primary care.

## Analytic Approach
Applied SPC using an XmR chart for active patient counts and a p-chart for DN4 neuropathic pain response rates across 24 months.

**XmR Chart — Active Patients:**
- Centre line (mean): 84.2 patients/month
- Control limits via moving range: UCL and LCL at ±3σ (σ = MR̄/1.128)
- OOC signals at months 4, 13, and 21

**p-Chart — DN4 Response Rate:**
- Baseline proportion: p̄ = 0.684 (68.4% DN4 responders), n = 100 evaluable patients/month
- σ_p = √(p̄(1−p̄)/n); UCL/LCL at p̄ ± 3σ_p
- OOC events at months 5, 14, and 22 (values: 0.574, 0.784, 0.594)

## Key Findings
- Month 4 surge in active patients correlates with Health Canada Versatis indication listing, CADTH review, and EFIC/CPS neuropathic pain guideline endorsement of topical lidocaine as a first-line option for localized PHN in elderly patients
- Month 13 decline reflects COVID neurology and pain clinic closures, PHN diagnosis deferrals, and zoster vaccination program disruptions reducing new PHN incidence
- Month 21 recovery driven by post-COVID PHN management catchup, aging population dynamics, and shingles vaccine awareness campaigns generating new referrals
- DN4 response OOC events signal localized neuropathic pain population heterogeneity and guide Grünenthal MSL educational outreach
- SPC framework enables distinction between true clinical performance shifts and secular trends in the aging pain patient population

## Tools & Methods
Python (NumPy, Matplotlib), XmR control chart, p-chart, SPC methodology, seed 273
