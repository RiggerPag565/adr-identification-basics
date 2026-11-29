# Task 1: Adverse Drug Reaction (ADR) Identification Basics

**Intern:** Samuel Enrique C. Patoc  
**Program:** VirtualWorks Pharmacovigilance Internship  

## Overview
This repository contains my original practical output for **Task 1: ADR Identification Basics**. The clinical scenarios in `patient_cases.md` are adapted directly from the core medication safety cases and error archetypes presented in Wachter and Gupta's ***Understanding Patient Safety* (3rd ed., Chapters 1 and 4)**, contextualized within **Philippine clinical and regulatory practice** (DOH Administrative Order No. 2011-0009 and FDA Philippines Center for Drug Regulation and Research – Pharmacovigilance Section).

## Repository Structure
* [`README.md`](README.md) – Project overview, textbook & regulatory methodology, and academic references.
* [`patient_cases.md`](patient_case.md) – Four anonymized clinical scenarios modeled on Wachter & Gupta's *Understanding Patient Safety* (Chapters 1 & 4).
* [`adr_analysis_answers.md`](adr_analysis_answers.md) – Complete step-by-step ADR and patient safety evaluations, suspected vs. concomitant drug differentiation, causality scoring, NCC MERP harm grading, and Philippine FDA reporting summaries.

## Analytical Frameworks Applied

### 1. Patient Safety & Medication Harm Frameworks (*Understanding Patient Safety*, 3rd ed.)
* **Nonpreventable ADRs vs. Preventable Adverse Drug Events (Chapter 1):** Distinguishing unavoidable drug reactions occurring despite appropriate prescribing (e.g., first-time ACE inhibitor angioedema) from preventable ADEs driven by drug–drug interaction oversight, look-alike/sound-alike (LASA) confusion, or dangerous abbreviations.
* **IHI Global Trigger Tool Clues (Chapter 1, Table 1-2):** Identifying chart "triggers" signaling an adverse drug event—specifically **abrupt medication stop**, **Vitamin K** administration, **Naloxone** rescue, and **50% Dextrose (D50W)** administration.
* **NCC MERP Harm Categorization (Chapter 1, Figure 1-2):** Grading clinical outcomes on the National Coordinating Council for Medication Error Reporting and Prevention (NCC MERP) Index—specifically **Category E** (temporary harm requiring intervention) and **Category F** (temporary harm requiring initial or prolonged hospitalization).
* **High-Risk Medication Error Archetypes (Chapter 4):**
  * *Drug–Drug Interaction & Transition-of-Care Monitoring Failure* (Amiodarone + Warfarin).
  * *Look-Alike / Sound-Alike (LASA) & Potency Confusion* (Morphine vs. Hydromorphone, Table 4-3).
  * *Dangerous Abbreviations & 10-Fold Dosing Errors* ("10 U" regular insulin misread as "100 units", Table 4-2).
  * *Conservative Prescribing Principles* (Table 4-4).

### 2. Pharmacovigilance Causality & Classification Frameworks
* **Mechanistic Classification:** Pharmacological Toxicity (Type A), Hypersensitivity/Idiosyncratic Reactions, and Medication-Error-Related Overdose Toxicity.
* **Onset & Severity Grading:** Acute (<60 min), Subacute (60 min–24 hr), or Latent (>2 days); Minor, Moderate, Severe (SAE), or Lethal.
* **Causality Assessment:** Bradford Hill Criteria, WHO-UMC Causality Scale, and the Naranjo Algorithm.

### 3. Philippine Regulatory Reporting Context
Under **DOH Administrative Order No. 2011-0009**, suspected ADRs and serious medication-related harm events are documented with the four minimum valid elements (identifiable patient initials/demographics, suspected reaction, suspected drug, and identifiable reporter) and submitted to the **FDA Philippines Pharmacovigilance Section** (via FDA eReporting, VigiMobile, or `pharmacovigilance@fda.gov.ph`) for entry into **VigiFlow** and global signal detection via **VigiBase**.

## Data Privacy Notice
All patient initials, ages, dates, and facility details in `patient_cases.md` are anonymized educational adaptations based on textbook safety archetypes in compliance with patient confidentiality standards.

## References
1. Department of Health (Philippines). *Administrative Order No. 2011-0009: National Policy and Program on Pharmacovigilance*. Manila: DOH; 2011.
2. Food and Drug Administration (FDA) Philippines. *Guidelines on Pharmacovigilance and Suspected Adverse Drug Reaction (ADR) Reporting*. Muntinlupa City: Center for Drug Regulation and Research.
3.  Naranjo CA, Busto U, Sellers EM, et al. A method for estimating the probability of adverse drug reactions. *Clin Pharmacol Ther*. 1981;30(2):239–245.
4.  Wachter RM, Gupta K. *Understanding Patient Safety*. 3rd ed. New York, NY: McGraw-Hill Education; 2018. (Chapter 1: The Nature and Frequency of Errors and Adverse Events; Chapter 4: Medication Errors).
5.  World Health Organization – Uppsala Monitoring Centre (WHO-UMC). *The Use of the WHO-UMC System for Standardised Case Causality Assessment*.
