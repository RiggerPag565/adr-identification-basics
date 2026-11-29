# ADR Identification & Causality Analysis (Answers)

**Intern:** Samuel Enrique C. Patoc
**Program:** VirtualWorks Pharmacovigilance Internship
**Case:** [`patient_case.md`](patient_case.md), M.C.D. (54/F, 61 kg), enalapril-associated angioedema

> ⚠️ Simulated training case. Framework references: Wachter & Gupta, *Understanding Patient Safety* (3rd ed.), plus WHO-UMC, Naranjo, ICH E2A/E2D and the Schumock-Thornton and Hartwig scales. Confirm figure and table numbers against your own copy of the book.

---

## 1. ADR Identification

**Suspected ADR: angioedema (lip, tongue and floor-of-mouth swelling) following enalapril.**

This meets the WHO definition of an adverse drug reaction: a noxious and unintended response to a drug at doses normally used in humans. Enalapril 5 mg is the label starting dose, taken as prescribed, for an approved indication. Until causality is assessed, the event is recorded as a **suspected** ADR.

| Item | Entry |
| :--- | :--- |
| MedDRA PT (primary) | **Angioedema** |
| Symptom terms (optional) | Lip swelling; Swollen tongue; Dysphagia; Dysphonia |
| Onset | 12-Nov-2026, about 10:00 |
| Time to onset | About 50 hours after the first dose (third dose, 2 hours after it) |
| Reporter type | Healthcare professional (spontaneous report) |
| Product status | Marketed drug, so this is **not** a SUSAR |

Check the PT and SOC in your licensed MedDRA browser and record the version used.

## 2. Suspect vs. Concomitant Drug

| Drug | Role | Reasoning |
| :--- | :--- | :--- |
| **Enalapril 5 mg PO OD** | **Suspect** | Started 2 days before onset. ACE inhibitors are a well-known cause of angioedema. Resolved after withdrawal. |
| Atorvastatin 20 mg PO HS | Concomitant, **unlikely** | Taken for 1 year without any reaction, no change in dose, and no new interaction. Angioedema with statins is very rare. |

No other possible triggers were found: no ARB, NSAID, DPP-4 inhibitor, sacubitril/valsartan, mTOR inhibitor, herbal product or OTC medicine, and no new food or allergen exposure.

## 3. Alternative Causes Considered

| Alternative | For / against |
| :--- | :--- |
| Allergic (histaminergic) angioedema or anaphylaxis | **Against:** no urticaria, itching, wheeze or hypotension, no known allergy, and **no response to epinephrine, antihistamine or steroid** |
| Hereditary angioedema (C1-inhibitor deficiency) | **Against:** no family history, no prior attacks, and **normal C4 during the attack** (C4 is usually low in an attack). The C1-inhibitor assay was not done, so it is not excluded. |
| Acquired C1-inhibitor deficiency | **Unlikely:** no lymphoproliferative disease or autoimmune history. Refer to allergy-immunology if it recurs off the ACE inhibitor. |
| Other drug triggers | None identified (see Section 2) |
| Infection, trauma, dental procedure | None documented |

## 4. Mechanism, Onset and Course

- **Mechanism:** ACE (kininase II) breaks down bradykinin and substance P. Inhibiting it lets bradykinin accumulate, which increases vascular permeability and causes submucosal swelling **without histamine-mediated urticaria or itching**. This explains the lack of response to epinephrine, antihistamines and steroids.
- **Classification:** **Type A (augmented, mechanism-based class effect)** occurring in a susceptible minority. Reduced activity of other bradykinin-degrading enzymes has been proposed as the susceptibility factor. Some textbooks call it "Type B-like" because it is rare and not dose-related in the usual sense. Pick one classification and state the reasoning.
- **Time to onset:** about 50 hours after the first dose, which is within the usual first-weeks window. Onset can also occur years later, so a late onset would not exclude the drug.
- **Time-of-onset terms:** latent relative to starting therapy (> 2 days), subacute relative to the dose (2 hours; 1–24 h window).
- **Course:** peak within hours, slow improvement, full resolution by about 48 hours. This is typical, since bradykinin angioedema often takes 24–72 hours.

## 5. Seriousness, Severity, Expectedness and Outcome

**Seriousness (ICH E2A criteria)**

| Criterion | Met? | Basis |
| :--- | :--- | :--- |
| Death | No | |
| Life-threatening | **No, as documented** | No stridor, SpO₂ 96%, vocal cords mobile, airway patent, no airway intervention |
| Hospitalization | **Yes** | HDU admission 12–14-Nov (the ADR was the reason for admission) |
| Disability / incapacity | No | |
| Congenital anomaly | No | |
| **Medically important event** | **Yes** | Angioedema is generally on the EMA important medical event list (verify the current version) |

Result: **serious** (hospitalization and medically important event). "Potential airway compromise" is not a seriousness criterion on its own.

Because the tongue base and supraglottis were swollen, a reviewer could argue for life-threatening. Request the treating physician's assessment in follow-up instead of downgrading or upgrading it yourself.

**Severity:** moderate to severe (tongue and floor-of-mouth involvement with dysphagia and dysphonia). Keep severity separate from seriousness.

**Expectedness:** **Expected (listed).** Angioedema is a labeled ADR of enalapril, so no SUSAR or product-specific signal is raised by this single case.

**Outcome:** Recovered / resolved on 14-Nov-2026.

**Action taken with suspect drug:** Drug withdrawn.

**Dechallenge:** Positive. Resolution followed withdrawal over about 48 hours. This is not confounded by treatment, because epinephrine, antihistamine and steroid produced no change.

**Rechallenge:** Not done, and **contraindicated**.

## 6. Causality Assessment

> Bradford Hill criteria are epidemiological criteria for judging a *population-level* association. They are not used for individual case causality, so this version leaves them out.

### WHO-UMC: **Probable / Likely**

- Reasonable time relationship to drug intake
- Unlikely to be explained by disease or other drugs
- Response to withdrawal is clinically reasonable
- Rechallenge not required

Why not **Certain**: no rechallenge (contraindicated) and the C1-inhibitor assay was unavailable, so hereditary and acquired angioedema are not fully excluded. Why not **Possible**: the alternative causes were reasonably excluded and the drug is a known cause.

### Naranjo: **+7 (Probable)**

| # | Question | Answer | Score |
| :-- | :--- | :--- | :--: |
| 1 | Previous conclusive reports of this reaction? | Yes (labeled, well established) | +1 |
| 2 | Event appeared after the drug was given? | Yes | +2 |
| 3 | Improved when the drug was stopped? | Yes | +1 |
| 4 | Reappeared on readministration? | Not done | 0 |
| 5 | Alternative causes that could on their own explain it? | No (normal C4 in attack, no other trigger, no allergen) | +2 |
| 6 | Reaction on placebo? | Not done | 0 |
| 7 | Toxic drug concentration? | Not measured | 0 |
| 8 | Dose-response relationship? | Not assessable | 0 |
| 9 | Similar reaction to the same or similar drug before? | No (first ACE inhibitor exposure) | 0 |
| 10 | Confirmed by objective evidence? | Yes (clinician exam, laryngoscopy) | +1 |
| | **Total** | | **+7** |

Sensitivity check: if Q5 is scored "Don't know" (because the C1-inhibitor assay was not done), the total is **+5**, which is still Probable (5–8).

## 7. Preventability and Patient-Safety Classification

**Preventability (Schumock-Thornton): Not preventable.**
- Enalapril was an appropriate class for the indication and was dosed at the label starting dose.
- No history of ACE inhibitor intolerance or angioedema.
- No interacting drug.
- No monitoring or prescribing error.

**Harm scale: use Hartwig severity, not NCC MERP.**
- The NCC MERP index categorizes harm from medication *errors*. There was no error here, so it does not apply.
- **Hartwig Level 4** (moderate): the drug was stopped, treatment was needed, and the ADR was the reason for admission. It becomes **Level 5** only if your hospital counts HDU as intensive care.

**IHI Global Trigger Tool clues:** abrupt medication stop; diphenhydramine use. Check these against the tool's current trigger list.

**Systems safeguards used:**
- Chart alert for ACE inhibitor angioedema
- Patient wallet card
- Allergy-immunology referral
- Return precautions

Label it as a drug **intolerance / ADR (non-allergic)** rather than an "allergy", so the mechanism is recorded correctly.

## 8. Notes on Realism for Philippine Practice

- **Choice of drug:** An ACE inhibitor is a legitimate first-line option, and generic enalapril is cheap and widely available. However, the 2020 Philippine hypertension CPG was adapted from the 2017 ACC/AHA guideline, and a Philippine journal article says that single-pill combinations are endorsed for stage 2 hypertension. The case therefore sets BP at about 142/88 (under 20/10 mmHg above goal) so that single-drug therapy fits. Many Philippine primary-care protocols start with amlodipine or losartan.
- **ACE inhibitor intolerance in Asians:** cough is the more common reason to switch than angioedema, which is rare (well under 1%).
- **ED care:** Steroid, antihistamine and epinephrine are commonly given because allergic angioedema cannot be excluded at the door. They are not expected to work for bradykinin angioedema. Airway protection is what matters. Icatibant, C1-inhibitor concentrate and plasma are off-label options with limited availability in the country.
- **Alternatives after ACE inhibitor angioedema:** a calcium channel blocker (as used here) or a thiazide-type diuretic. An ARB has a small but real cross-reaction risk and is considered only with specialist advice.

## 9. Reporting and Follow-up

- **Route:** spontaneous report from a healthcare professional. For a marketing authorization holder (MAH), a serious ADR report is generally due within **15 calendar days** of receipt (ICH E2D). Confirm the current FDA Philippines requirements and report format with your Regulatory Affairs lead.
- **Valid report check:** identifiable patient (initials, age, sex), identifiable reporter, suspect drug and adverse event are all present.
- **Request in follow-up:**
  - Batch/lot number and manufacturer of the enalapril
  - The treating physician's assessment of life-threatening vs. not
  - C1-inhibitor results if later available
  - Outcome of the allergy-immunology referral
  - Any recurrence off the ACE inhibitor
