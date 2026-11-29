# ADR Identification & Causality Analysis

**Prepared by:** Samuel Enrique C. Patoc, Pharmacovigilance Intern, VirtualWorks Pharmacovigilance Internship
**Submitted for review by:** PV Associate / Supervisor
**Case:** [`patient_case.md`](patient_case.md), M.C.D. (54/F, 61 kg), suspected enalapril-associated angioedema

> ⚠️ Simulated training case. All details are fictional.

**References I used:** WHO definition of an ADR; WHO-UMC and Naranjo causality methods; ICH E2A (seriousness) and E2D (post-marketing reporting); Schumock-Thornton (preventability); Hartwig (severity); and Wachter & Gupta, *Understanding Patient Safety* (3rd ed.) for the patient-safety framing.

---

## 1. Is this an ADR?

I classified the event as a **suspected ADR: angioedema of the lips, tongue and floor of the mouth after enalapril.**

I checked it against the WHO definition (a noxious, unintended response at doses normally used in humans):
- The swelling is noxious (it threatened the airway and needed hospital care).
- It is unintended.
- The dose was the label starting dose (enalapril 5 mg), taken as prescribed, for an approved indication.

I am calling it *suspected* until the causality assessment in Section 6 is done.

| Item | My entry |
| :--- | :--- |
| MedDRA PT | **Angioedema** (I would also code Lip swelling, Swollen tongue, Dysphagia and Dysphonia only if the workflow codes symptoms separately) |
| Onset | 12-Nov-2026, about 10:00 |
| Time to onset | About 50 hours after the first dose; 2 hours after the third dose |
| Report type | Spontaneous report from a healthcare professional |
| Product status | Marketed drug, so not a SUSAR |

I still need to confirm the PT and SOC in the MedDRA browser and note the version.

## 2. Which drug is the suspect?

| Drug | My classification | Why |
| :--- | :--- | :--- |
| **Enalapril 5 mg PO OD** | **Suspect** | Started 2 days before onset. ACE inhibitors are a well-known cause of angioedema. The swelling resolved after the drug was stopped. |
| Atorvastatin 20 mg PO HS | Concomitant, **unlikely** | She took it for 1 year with no reaction and no change in dose. Statin angioedema is very rare. |

In my first draft I wrote that atorvastatin was "ruled out" because it was continued during the admission. I corrected that, because continuing it does not show it is safe (the improvement is evidence about enalapril). The reasons above are the correct ones, and "ruled out" is too strong, so I used "unlikely".

I also checked the history for other possible triggers (ARBs, NSAIDs, DPP-4 inhibitors, sacubitril/valsartan, mTOR inhibitors, herbals, OTC drugs, new foods, seafood) and found none documented.

## 3. What else could explain it?

| Alternative | My assessment |
| :--- | :--- |
| Allergic angioedema or anaphylaxis | Unlikely. No urticaria, itching, wheeze or hypotension, no known allergy, and no response to epinephrine, antihistamine or steroid. |
| Hereditary angioedema | Unlikely. No family history, no prior attacks, and C4 was normal during the attack (it is usually low). The C1-inhibitor assay was not available, so I cannot fully exclude it. |
| Acquired C1-inhibitor deficiency | Unlikely. No lymphoproliferative or autoimmune history. |
| Another drug | None identified. |
| Infection, trauma, dental procedure | None documented. |

## 4. Mechanism, onset and course

- **Mechanism:** ACE (kininase II) degrades bradykinin and substance P. Enalapril blocks it, so bradykinin accumulates, vessels become more permeable, and tissue swells without hives or itching. This also explains why epinephrine, antihistamine and steroid did not help.
- **Classification:** I classified it as **Type A (augmented, mechanism-based class effect)** in a susceptible minority. I know some sources call it "Type B-like" because it is rare and not dose-related in the usual sense, so I would like my reviewer's view on this.
- **Time of onset:** latent relative to starting therapy (more than 2 days), subacute relative to the dose (2 hours). I also noted that ACE inhibitor angioedema can start years after the first dose, so a late onset would not exclude the drug.
- **Course:** it peaked within hours and resolved fully in about 48 hours.

## 5. Seriousness, severity, expectedness, outcome

**Seriousness (ICH E2A)**

| Criterion | My answer | Basis |
| :--- | :--- | :--- |
| Death | No | |
| Life-threatening | **No, as documented** | No stridor, SpO₂ 96%, vocal cords mobile, airway patent, no airway intervention |
| Hospitalization | **Yes** | HDU admission 12–14-Nov. The ADR was the reason for admission. |
| Disability / incapacity | No | |
| Congenital anomaly | No | |
| Medically important event | **Yes** | Angioedema is generally on the EMA important medical event list (I need to verify the current version) |

**Result: serious** (hospitalization and medically important event).

My first draft justified seriousness by "potential airway compromise". I corrected this, because a potential risk is not a seriousness criterion on its own.

The tongue base and supraglottis were swollen, so a reviewer could argue it was life-threatening. I did not decide that myself. I would ask the treating physician for their assessment in follow-up.

**Severity:** moderate to severe (tongue and floor-of-mouth swelling, dysphagia, dysphonia). I kept this separate from seriousness, since my first draft mixed the two.

**Expectedness:** **Expected (listed).** Angioedema is a labeled reaction of enalapril, so this single case does not raise a SUSAR or a new safety signal.

**Outcome:** Recovered on 14-Nov-2026.

**Action taken:** Drug withdrawn.

**Dechallenge:** Positive. It resolved after withdrawal. Treatment did not confound this, because epinephrine, antihistamine and steroid produced no change.

**Rechallenge:** Not done, and it is contraindicated.

## 6. Causality

### Methods I used

I used **WHO-UMC as the primary category** and **Naranjo as a cross-check**. Naranjo was designed for individual cases in routine care, so it suits this case. It would not be the main method in a clinical trial, where the investigator's and sponsor's "reasonable possibility" judgment is the regulatory standard.

My first draft also listed Bradford Hill criteria. I removed them, because they judge population-level associations and are not used for individual case causality.

### WHO-UMC: **Probable / Likely**

- Reasonable time relationship to drug intake
- Unlikely to be explained by disease or other drugs
- Response to withdrawal is clinically reasonable
- Rechallenge not required

I did not choose **Certain** because there was no rechallenge (it is contraindicated) and the C1-inhibitor assay was unavailable, so hereditary and acquired angioedema are not fully excluded. I did not choose **Possible** because the alternatives were reasonably excluded and the drug is a known cause.

### Naranjo: **+7 (Probable)**

| # | Question | My answer | Score |
| :-- | :--- | :--- | :--: |
| 1 | Previous conclusive reports? | Yes (labeled, well established) | +1 |
| 2 | Event after the drug was given? | Yes | +2 |
| 3 | Improved when the drug was stopped? | Yes | +1 |
| 4 | Reappeared on readministration? | Not done | 0 |
| 5 | Alternative causes that could explain it alone? | No (normal C4 in attack, no other trigger, no allergen) | +2 |
| 6 | Reaction on placebo? | Not done | 0 |
| 7 | Toxic drug concentration? | Not measured | 0 |
| 8 | Dose-response? | Not assessable | 0 |
| 9 | Similar reaction to same or similar drug before? | No (first ACE inhibitor exposure) | 0 |
| 10 | Objective confirmation? | Yes (clinician exam, laryngoscopy) | +1 |
| | **Total** | | **+7** |

**Where I am least certain:** Q5. Because the C1-inhibitor assay was not done, "Don't know" is arguable. Scoring Q5 as 0 gives **+5**, which is still Probable (5–8), so my conclusion does not change.

## 7. Preventability and harm

**Preventability (Schumock-Thornton): not preventable.**
- Enalapril was an appropriate class for the indication.
- It was given at the label starting dose.
- She had no history of ACE inhibitor intolerance or angioedema.
- There was no interacting drug and no prescribing or monitoring error.

**Harm scale:** my first draft used NCC MERP Category F. I removed it, because that index grades harm from medication *errors* and there was no error here. I used the **Hartwig severity scale** instead: **Level 4 (moderate)**, because the drug was stopped, treatment was needed, and the ADR was the reason for admission. It would be Level 5 only if the hospital counts HDU as intensive care.

**IHI Global Trigger Tool clues:** abrupt medication stop; diphenhydramine use. I need to check these against the tool's current trigger list.

**Safeguards documented:**
- Chart alert for ACE inhibitor angioedema
- Wallet card
- Allergy-immunology referral
- Return precautions

I would record this as a drug **intolerance / ADR (non-allergic)** rather than an "allergy", so the mechanism is recorded correctly.

## 8. Notes on how realistic the case is for the Philippines

- **Drug choice:** An ACE inhibitor is a valid first-line option, and generic enalapril is cheap and widely available. The 2020 Philippine hypertension CPG was adapted from the 2017 ACC/AHA guideline, and a Philippine journal article says single-pill combinations are endorsed for stage 2 hypertension. For that reason the case uses a BP of about 142/88 (under 20/10 mmHg above goal), which makes single-drug therapy reasonable. Many Philippine primary-care protocols start with amlodipine or losartan.
- **ED care:** Epinephrine, antihistamine and steroid are commonly given because allergic angioedema cannot be excluded at presentation. They are not expected to work in bradykinin angioedema. Airway protection is what matters. Icatibant and C1-inhibitor concentrate are off-label options with limited local availability.
- **Next antihypertensive:** a calcium channel blocker (used here) or a thiazide-type diuretic. An ARB carries a small but real cross-reaction risk and should be considered only with specialist advice.

## 9. Reporting and follow-up

- **Valid report:** I confirmed the four minimum elements: identifiable patient (initials, age, sex), identifiable reporter, suspect drug and adverse event.
- **Route:** a spontaneous report from a healthcare professional. For a marketing authorization holder, a serious ADR is generally due within **15 calendar days** of receipt (ICH E2D). I still need to confirm the current FDA Philippines requirements with my supervisor.
- **Follow-up I would request from the reporter:**
  - Batch/lot number and manufacturer of the enalapril
  - The treating physician's assessment of whether it was life-threatening
  - C1-inhibitor result if it becomes available
  - Outcome of the allergy-immunology referral
  - Any recurrence off the ACE inhibitor
  
