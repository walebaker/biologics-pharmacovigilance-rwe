# Post-Market Biologics Pharmacovigilance & Signal Detection (U.S. FDA FAERS)

## Executive Summary
Post-market pharmacovigilance and Real-World Evidence (RWE) signal detection are critical for characterizing class-specific immune-related adverse events (irAEs) across oncology biologics. Using **108,990 adverse event reports** queried from the live **U.S. FDA Adverse Event Reporting System (`openFDA FAERS`) REST API**, this project combines **Python** and **SQL Common Table Expressions (CTEs)** to calculate MedDRA preferred-term reporting rates and intra-class **Proportional Reporting Ratios (PRR)** across three landmark immune checkpoint inhibitors: **Pembrolizumab** ($n = 37,528$), **Nivolumab** ($n = 50,035$), and **Ipilimumab** ($n = 21,427$).

![FDA FAERS Checkpoint Inhibitor Safety Signals](faers_checkpoint_safety_signals.png)

---

## Key Pharmacovigilance & Clinical Pharmacology Findings
1. **Anti-CTLA-4 Gastrointestinal Toxicity Signal (`Ipilimumab`):**
   * **Colitis** accounted for **6.47%** of all Ipilimumab reports ($n = 1,387$), yielding an intra-class **Relative PRR of 2.43**—more than double the reporting rate observed for anti-PD-1 comparators Nivolumab ($2.71\%$, $\text{PRR} = 0.69$) and Pembrolizumab ($2.51\%$, $\text{PRR} = 0.65$).
   * **Diarrhoea** similarly demonstrated elevated disproportionality for Ipilimumab (**7.52%**, $\text{PRR} = 1.30$) relative to Nivolumab ($5.93\%$, $\text{PRR} = 0.96$) and Pembrolizumab ($5.56\%$, $\text{PRR} = 0.87$).
2. **Anti-PD-1 Endocrine & Cutaneous Signals (`Pembrolizumab` & `Nivolumab`):**
   * **Hypothyroidism** was disproportionately reported for anti-PD-1 agents **Pembrolizumab** ($2.68\%$, $\text{PRR} = 1.13$) and **Nivolumab** ($2.54\%$, $\text{PRR} = 1.05$) compared to Ipilimumab ($1.98\%$, $\text{PRR} = 0.76$).
   * **Rash** exhibited consistent reporting across all three biologics (~2.84%–3.13%), with modest elevation for Pembrolizumab ($\text{PRR} = 1.08$).
3. **Real-World Data (RWD) Methodological Caveat:**
   * Because openFDA `count` queries return top-$N$ MedDRA preferred terms per product, lower-frequency events (`HEPATITIS` at $1.86\%$ for Ipilimumab) fell outside the top-30 cutoff for anti-PD-1 comparators—highlighting the importance of explicit denominator verification in spontaneous reporting analyses.

---

## Technical Architecture & Methods
* **Regulatory API Ingestion (`Python`, `requests`, `pandas`):** Queried live U.S. FDA FAERS endpoints for MedDRA reaction counts and total product report denominators across three monoclonal antibody checkpoint inhibitors.
* **Relational Disproportionality Modeling (`SQLite`, `SQL CTEs`):** Engineered multi-stage SQL `WITH` Common Table Expressions (`cohort_totals`, `drug_totals`, `grand_total`) to compute exact reporting percentages and comparator-adjusted Proportional Reporting Ratios (PRR).
* **Safety Visualization (`matplotlib`):** Generated a two-panel pharmacovigilance summary contrasting absolute reporting rates (%) against baseline-parity PRR thresholds ($\text{PRR} = 1.0$).

---

## Repository Structure
* `01_fda_faers_checkpoint_safety_signals.ipynb` — End-to-end Jupyter Notebook containing openFDA API extraction, SQLite PRR queries, and visualizations.
* `faers_checkpoint_safety_signals.png` — Exported post-market irAE reporting rate and Relative PRR chart.

---

### Author
**Adewale David Taiwo** — MSc Protein Science & Biotechnology | MBA Health Business Management | Data Scientist & Bioinformatics Analyst  
[Connect on LinkedIn](https://linkedin.com)
