### Clinical Pharmacist · Clinical AI Workflows & Evaluation Guardrails

I'm a clinical pharmacist building practical AI workflows, deterministic evaluation guardrails, and structured healthcare data extraction pipelines. My work focuses on reducing real clinical bottlenecks—avoidable Prior Authorizations, biosimilar substitution checks, long-term care polypharmacy, and OTC safety—by pairing pharmacy domain rigor with automated schema and safety checks. Every project below runs live in 1 click (zero install) with before-and-after `/sample_data` and reproducible verification tests.

#### Clinical Pharmacy & Healthcare AI Projects

- **[Ambulatory Care Formulary Quick-Check](https://github.com/finchtuna/formulary-checker)** — Offline-ready California Medi-Cal Rx formulary & PA cheat sheet (42,365 NDCs across Type 2 Diabetes, Hypertension, Hyperlipidemia, and Asthma) with 3-layer route-leak & Code I verification guardrails.  
  [Live Demo](https://finchtuna.github.io/formulary-checker/) · [2-Min Cap Walkthrough](#) · [Sample Data](https://github.com/finchtuna/formulary-checker/tree/main/sample_data)

- **[FDA Purple Book Quick-Check](https://github.com/finchtuna/purple-book-redesign)** — Consolidates 2,173 FDA biologic licensing rows into 832 canonical BLAs for instant Reference → Biosimilar / Interchangeable family lookup and 3-way comparison, gated by FDA `351(a)`/`351(k)` regulatory invariants.  
  [Live Demo](https://finchtuna.github.io/purple-book-redesign/) · [2-Min Cap Walkthrough](#) · [Sample Data](https://github.com/finchtuna/purple-book-redesign/tree/master/sample_data)

- **[SNF Medication Safety Checker](https://github.com/finchtuna/nursing-home-med-checker)** — Zero-dependency deterministic geriatric rules engine (AGS Beers Criteria, Opioid+Benzo FDA Black Box, CMS F758/GDR antipsychotics, Fall Risk, Lab monitoring) with 4 synthetic SNF charts and a live custom med checker.  
  [Live Demo](https://finchtuna.github.io/nursing-home-med-checker/) · [2-Min Cap Walkthrough](#) · [Sample Data](https://github.com/finchtuna/nursing-home-med-checker/tree/master/sample_data)

- **[OTC Clinical Decision & Safety Engine](https://github.com/finchtuna/otc-decision-engine)** — 32 self-care OTC conditions enforcing 10 deterministic safety invariants (Big-3 hidden ingredient overlap detection, Reye's syndrome <18 block, FDA <4 cold block, Beers ≥65, red-flag referral suppression).  
  [Live Demo](https://finchtuna.github.io/otc-decision-engine/) · [2-Min Cap Walkthrough](#) · [Sample Data](https://github.com/finchtuna/otc-decision-engine/tree/master/sample_data)

- **[Inito Fertility Hormone Chart Interpreter](https://github.com/finchtuna/inito-interpreter)** — Women's-health pharmacist pattern analysis across urine E3G, Beta-LH, and PdG trends with inline SVG charting, periovulatory NSAID / preconception TSH checks, ASRM referral triggers, and mandatory device-limitation disclosures.  
  [Live Demo](https://finchtuna.github.io/inito-interpreter/) · [2-Min Cap Walkthrough](#) · [Sample Data](https://github.com/finchtuna/inito-interpreter/tree/master/sample_data)
