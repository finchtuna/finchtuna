### Clinical Pharmacist · Healthcare AI Workflows & Safety Guardrails

I'm a clinical pharmacist building practical clinical tools, deterministic safety guardrails, and healthcare data extraction pipelines. Every project below tackles a real everyday bottleneck in pharmacy and healthcare operations—avoidable Prior Authorizations, biosimilar substitution checks, nursing home medication safety, OTC drug overlaps, hormone chart interpretation, and legacy pathology report indexing—with **zero-install live web apps** you can click and test in 30 seconds.

#### Live Interactive Clinical Tools (Click Any App to Try — No Login or Setup)

- **[Ambulatory Care Formulary Quick-Check](https://github.com/finchtuna/formulary-checker)** — Look up which diabetes, blood pressure, cholesterol, and asthma medications California Medi-Cal Rx covers **without a Prior Authorization (PA)**—and catch brand-only traps (like *Symbicort* vs. generic *Breyna*) before prescribing.  
  **[Open Live App](https://finchtuna.github.io/formulary-checker/)** · [Before & After Sample Data](https://github.com/finchtuna/formulary-checker/tree/main/sample_data)

- **[Surgical Pathology Biorepository Extractor](https://github.com/finchtuna/surgical-pathology-extractor)** — Offline PDF/OCR extraction pipeline built to help migrate 5,000+ legacy surgical pathology reports into a searchable tissue inventory (extracting tissue type, cancer subtype, and pathology assessment with a human verification step for ~50 reports/day).  
  **[Open Live App](https://finchtuna.github.io/surgical-pathology-extractor/)** · [Before & After Sample Data](https://github.com/finchtuna/surgical-pathology-extractor/tree/main/sample_data)

- **[FDA Purple Book Quick-Check](https://github.com/finchtuna/purple-book-redesign)** — Search 2,173 FDA biologic records grouped into 832 clean products to see which biologic drugs (like *Humira*) have **Biosimilars** and which are FDA-designated **Interchangeable** (eligible for pharmacy substitution).  
  **[Open Live App](https://finchtuna.github.io/purple-book-redesign/)** · [Before & After Sample Data](https://github.com/finchtuna/purple-book-redesign/tree/master/sample_data)

- **[SNF Medication Safety Checker](https://github.com/finchtuna/nursing-home-med-checker)** — Reviews nursing home resident medication lists for geriatric hazards (opioid + sedative Black Box combinations, Beers Criteria drugs for adults 65+, fall-risk overload, and antipsychotic compliance) and drafts a consultant pharmacist review.  
  **[Open Live App](https://finchtuna.github.io/nursing-home-med-checker/)** · [Before & After Sample Data](https://github.com/finchtuna/nursing-home-med-checker/tree/master/sample_data)

- **[OTC Clinical Decision & Safety Engine](https://github.com/finchtuna/otc-decision-engine)** — Checks 32 common over-the-counter symptoms against 10 hard safety rules—automatically blocking hidden ingredient overlaps (like taking *Tylenol* on top of *NyQuil*), aspirin under age 18, cold meds under age 4, and red-flag symptoms that need a doctor.  
  **[Open Live App](https://finchtuna.github.io/otc-decision-engine/)** · [Before & After Sample Data](https://github.com/finchtuna/otc-decision-engine/tree/master/sample_data)

- **[Inito Fertility Hormone Chart Interpreter](https://github.com/finchtuna/inito-interpreter)** — Visualizes at-home urine hormone trends (E3G, Beta-LH, PdG) and flags common clinical pitfalls—PCOS multi-peak patterns, NSAIDs taken during the fertile window, preconception thyroid (TSH) targets, and fertility referral timelines.  
  **[Open Live App](https://finchtuna.github.io/inito-interpreter/)** · [Before & After Sample Data](https://github.com/finchtuna/inito-interpreter/tree/master/sample_data)
