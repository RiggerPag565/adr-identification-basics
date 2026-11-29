# ADR Identification Basics: Answer

**Intern:** Samuel Enrique C. Patoc, VirtualWorks Pharmacovigilance Internship
**Case:** [`patient_case.md`](patient_case.md), M.C.D., 54 F, 61 kg

> ⚠️ Simulated training case. All details are fictional.

**Task:** Review symptoms, medication history and timeline to decide whether the reaction is drug-related, and identify the suspected drug.

---

## One-liner

54 F, newly diagnosed HTN, ACEi-naïve. Orolingual angioedema about 2 h after the 3rd dose of enalapril 5 mg. No urticaria, no wheeze, no hypotension. Airway patent on FNL. Admitted to HDU. Resolved in about 48 h off drug.

**Answer: suspected ADR (ACE inhibitor-induced angioedema). Suspect drug: enalapril.**

---

## 1. Symptoms

| Finding | Interpretation |
| :--- | :--- |
| Tingling, then painless swelling of upper and lower lips | Onset of angioedema |
| Spread to tongue and floor of mouth, mild dysphagia, muffled ("hot potato") voice | Oropharyngeal involvement. Airway at risk. |
| Non-pitting edema of lips and anterior tongue | Deep submucosal swelling |
| **No urticaria, no pruritus** | Not histaminergic |
| No wheeze, no hypotension | Not anaphylaxis |
| No stridor, SpO₂ 96% RA. FNL: tongue base and mild supraglottic edema, cords mobile, airway patent | Not a critical airway yet. Needs observation. |
| **No response to IM epinephrine, IV diphenhydramine, IV methylprednisolone** | Non-mast-cell mechanism |
| **C4 normal during the attack** | Against C1-INH deficiency (C4 is usually low in an attack) |

## 2. Medication history

| Drug | Dose | Start | Exposure | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Enalapril** | 5 mg PO OD (AM) | 10-Nov-2026 | 3 doses, ACEi-naïve | **Suspect** |
| Atorvastatin | 20 mg PO HS | About Nov 2025 | 1 yr, stable, no prior reaction | Concomitant, **unlikely** |

- No ARB, NSAID, DPP-4 inhibitor, sacubitril/valsartan, mTOR inhibitor, herbal or OTC product.
- No known drug or food allergy. No prior angioedema. No family history of recurrent swelling.
- No new food, seafood, sting, infection or dental procedure before onset.

## 3. Timeline

| Date / time | Event |
| :--- | :--- |
| 10-Nov-2026 (Day 1), about 08:00 | First enalapril dose. No symptoms. |
| 11-Nov (Day 2), about 08:00 | 2nd dose. No symptoms. |
| **12-Nov (Day 3), about 08:00** | **3rd dose** (about 50 h after the first) |
| **12-Nov, about 10:00** | **Lip swelling onset** (2 h post-dose), then tongue and floor of mouth |
| 12-Nov, 12:15 | ED arrival. Epinephrine, H1 blocker and steroid given with no change. Enalapril stopped. HDU admission. |
| 13-Nov | Lips improving. Tongue still mildly enlarged. |
| **14-Nov** | **Fully resolved.** Discharged. |

Time to onset: about 50 h from first dose, 2 h from last dose. Onset after starting the drug, resolution after stopping it.

## 4. Is it drug-related?

**Yes, probably. It meets the WHO definition of an ADR:** noxious, unintended, at a normal dose (5 mg is the label starting dose), for an approved indication.

**For enalapril**
- Temporal fit: onset on therapy, within hours of a dose.
- Known class effect. ACE inhibitors block kininase II, so bradykinin accumulates, vessels leak, and tissue swells without hives or itching. This explains the lack of response to epinephrine, antihistamine and steroid.
- **Positive dechallenge:** resolved after withdrawal.
- Rechallenge not done and contraindicated.

**Alternatives**

| Alternative | Verdict |
| :--- | :--- |
| Allergic angioedema / anaphylaxis | Unlikely. No urticaria, wheeze or hypotension, no response to epi/H1/steroid. |
| Hereditary angioedema | Unlikely. No family history, no prior attacks, normal C4 in attack. C1-INH not assayed, so not fully excluded. |
| Atorvastatin | Unlikely. 1 yr, stable, no reaction. Statin angioedema is very rare. |
| Other drug, infection, trauma | None identified |

**Causality**
- **WHO-UMC: Probable / Likely.** Plausible timing, unlikely from other causes, reasonable response to withdrawal. Not Certain because no rechallenge and C1-INH not tested.
- **Naranjo: +7 (Probable).** Previous reports +1, event after drug +2, improved on withdrawal +1, no alternative cause +2, objective confirmation +1. Rechallenge, placebo, drug level, dose-response and prior similar reaction all score 0.
- **Weak point:** the "no alternative cause" item. If scored "Don't know" because C1-INH was not done, the total is +5, still Probable.

## 5. Suspected drug

**Enalapril 5 mg PO OD.** Atorvastatin is not suspected.

---

## Conclusion

- **ADR:** angioedema (lips, tongue, floor of mouth)
- **Drug-related:** yes
- **Suspect drug:** enalapril
- **Causality:** probable (WHO-UMC), Naranjo +7
- **Seriousness:** serious (hospitalization). Not life-threatening as documented.
- **Action:** enalapril permanently discontinued. ACE inhibitor intolerance documented. Amlodipine substituted.
