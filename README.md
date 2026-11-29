# Task 1: Adverse Drug Reaction (ADR) Identification Basics

## Overview
This repository contains my original practical output for **Task 1: ADR Identification Basics** under the VirtualWorks Pharmacovigilance Track. It applies core pharmacovigilance principles—ADR classification, onset and severity grading, causality assessment (Bradford Hill criteria, WHO-UMC scale, and Naranjo Algorithm), and regulatory reporting—to synthetic clinical scenarios contextualized within **Philippine clinical and regulatory practice** (Department of Health Administrative Order No. 2011-0009 and FDA Philippines Center for Drug Regulation and Research – Pharmacovigilance Section).

## Repository Structure
* `README.md` – Project overview, methodology, and theoretical framework summary.
* `patient_cases.md` – Four anonymized, synthetic patient case scenarios reflecting common clinical presentations in the Philippines (outpatient and inpatient settings).
* `adr_analysis_answers.md` – Complete step-by-step ADR evaluations, suspected vs. concomitant drug differentiation, causality scoring, and Philippine FDA Suspected ADR Report summaries.

## Theoretical & Regulatory Framework Applied
1. **ADR Mechanism & Classification:**
   * **Pharmacological Toxicity (Type A):** Augmented, dose-dependent, and predictable from the drug's mechanism of action (e.g., excessive calcium channel blockade causing severe hypotension).
   * **Pathological Toxicity:** Direct organ/tissue damage caused by toxic drug metabolites (e.g., NAPQI-mediated hepatotoxicity from paracetamol when glutathione stores are depleted).
   * **Allergic / Hypersensitivity Reactions (Types I–IV):** Immune-mediated reactions requiring prior sensitization (Type I IgE-mediated immediate; Type II IgG/IgM cytolytic; Type III immune-complex/Arthus; Type IV T-cell/macrophage delayed).
   * **Pharmacogenetic Variations:** Genetic differences in metabolizing enzymes or red blood cell enzymes altering drug response (e.g., primaquine-induced hemolysis in G6PD-deficient individuals).
   * **Teratogenicity:** Drug-induced fetal malformations or developmental harm across gestational windows (especially days 18–55 of organogenesis; FDA pregnancy risk categories A, B, C, D, and X).
2. **Time of Onset & Severity Grading:**
   * **Onset:** *Acute* (<60 minutes), *Subacute* (60 minutes to 24 hours), or *Latent* (>2 days).
   * **Severity:** *Minor* (no treatment/antidote or prolonged stay required), *Moderate* (requires therapy change, treatment, or ≥1 day prolonged hospitalization), *Severe* (life-threatening, permanent damage, or intensive care required), or *Lethal* (directly or indirectly contributes to death).
3. **Causality Assessment Tools:**
   * **Bradford Hill Criteria:** Temporal relationship, biological plausibility, dose-response (dechallenge), and consistency (rechallenge).
   * **WHO-UMC Causality Scale & Naranjo Algorithm:** Structured probability grading (*Certain/Definite*, *Probable*, *Possible*, *Unlikely*).
4. **Philippine Regulatory Reporting Context:**
   * Under **DOH Administrative Order No. 2011-0009**, suspected ADRs are submitted to the **FDA Philippines Pharmacovigilance Section** (via the FDA eReporting system, VigiMobile app, or `pharmacovigilance@fda.gov.ph`) for coding into **VigiFlow** and global sharing via **VigiBase**.

## Data Privacy Notice
All patient initials, ages, dates, and batch/lot numbers in `patient_cases.md` are completely synthetic and created solely for educational assessment in compliance with patient confidentiality guidelines.
