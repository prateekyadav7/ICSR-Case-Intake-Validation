# Safety Signal Review Capstone

**Track:** Pharmacovigilance  
**Level:** Beginner-friendly

## 1. Objective
To analyse the supplied adverse drug reaction (ADR) dataset, identify a potential safety signal, evaluate patient outcomes and recommend follow-up investigations and risk-minimization measures.

## 2. Dataset Overview

- Total ADR reports: 8
- Male patients: 4
- Female patients: 4
- Age range: 28–71 years
- Suspected drugs: 8
- Data type: Synthetic ADR reports

## 3. Case Summary

| Report ID | Suspected Drug | Adverse Reaction | Severity | Outcome |
|---|---|---|---|---|
| ADR-9001 | Amoxicillin | Skin Rash & Hives | Mild | Recovered |
| ADR-9002 | Atorvastatin | Severe Muscle Myalgia | Moderate | Recovering |
| ADR-9003 | Ciprofloxacin | Tendonitis | Severe | Hospitalized |
| ADR-9004 | Ibuprofen | Gastric Ulcer Bleed | Severe | Hospitalized |
| ADR-9005 | Lisinopril | Persistent Dry Cough | Mild | Recovered |
| ADR-9006 | Metformin | Nausea & Diarrhea | Mild | Recovered |
| ADR-9007 | Warfarin | Uncontrolled Hemorrhage | Life-Threatening | Hospitalized |
| ADR-9008 | Paclitaxel | Peripheral Neuropathy | Moderate | Not Recovered |

## 4. Severity Analysis

| Severity | Cases | Percentage |
|---|---:|---:|
| Mild | 3 | 37.5% |
| Moderate | 2 | 25% |
| Severe | 2 | 25% |
| Life-Threatening | 1 | 12.5% |
| Total | 8 | 100% |

**Interpretation:** Three cases were mild, two moderate, two severe and one life-threatening.

## 5. Seriousness Analysis

- Hospitalized outcomes: 3 cases.
- Life-threatening severity: 1 case.
- The warfarin-associated hemorrhage was the most critical reported reaction.

Note: Severity and regulatory seriousness are different concepts. The dataset does not provide all regulatory seriousness criteria.

## 6. Patient Outcome Analysis

| Outcome | Cases | Percentage |
|---|---:|---:|
| Recovered | 3 | 37.5% |
| Recovering | 1 | 12.5% |
| Hospitalized | 3 | 37.5% |
| Not Recovered | 1 | 12.5% |
| Total | 8 | 100% |

**Interpretation:** Three patients had a recovered outcome, one was recovering, three had hospitalization recorded and one was not recovered.

## 7. Reporting Trend Analysis

- Total reports: 8.
- Reaction onset ranged from 1 to 30 days.
- Earliest onset: Metformin-associated nausea and diarrhea (1 day).
- Latest onset: Paclitaxel-associated peripheral neuropathy (30 days).
- No suspected drug was repeated.

**Limitation:** Actual reporting trends over time cannot be determined because report dates are not provided.

## 8. Potential Safety Signal Identification

**Selected potential signal: Ciprofloxacin-associated tendonitis**

Case details:
- Report ID: ADR-9003
- Suspected drug: Ciprofloxacin
- Adverse reaction: Tendonitis
- Reaction onset: 7 days
- Severity: Severe
- Outcome: Hospitalized

### Reason for Selection

1. Tendonitis was reported after ciprofloxacin exposure.
2. The reaction was classified as severe.
3. Hospitalization was recorded.
4. Tendon-related adverse reactions are a recognized safety concern associated with fluoroquinolone antibiotics.

### Alternative Explanations

- Age-related tendon disorders.
- Physical activity or sports injury.
- Pre-existing musculoskeletal conditions.
- Concomitant medications.
- Other underlying medical conditions.

**Assessment:** This is a potential safety signal for further evaluation. A single case cannot establish causality or confirm a new signal.

## 9. Follow-up Evidence Required

1. Complete patient medical history.
2. Previous history of tendon disorders.
3. Concomitant medications, especially corticosteroids.
4. Exact ciprofloxacin dose and treatment duration.
5. Clinical examination and diagnostic reports.
6. Recovery status and follow-up information.
7. Similar cases from larger pharmacovigilance databases.

## 10. Risk-Minimization Measures

- Inform healthcare professionals about tendon-related adverse reactions.
- Educate patients about tendon pain and swelling.
- Advise patients to seek medical attention if tendon symptoms occur.
- Review patient risk factors before prescribing.
- Monitor and document suspected adverse reactions.
- Follow applicable product-label precautions.

## 11. Risk-Minimization Questions

1. Are patients informed about tendon injury risks before ciprofloxacin treatment?
2. Are high-risk patients identified before prescribing?
3. Is appropriate patient counselling provided?
4. Are suspected adverse reactions reported to pharmacovigilance authorities?
5. Are healthcare professionals following recommended precautions?

## 12. Overall Conclusion

The analysis of eight synthetic ADR reports identified different adverse reactions associated with eight suspected drugs.

Three cases had hospitalization recorded, including one life-threatening case associated with warfarin.

Ciprofloxacin-associated tendonitis was selected as a potential safety signal because of its severe classification and hospitalization outcome.

However, the dataset is small and contains only one report per suspected drug. Further investigation, additional clinical information and larger safety datasets are required before drawing conclusions about causality.

This assessment does not establish a causal relationship between any suspected drug and the reported adverse reaction.

## 13. Study Limitations

- Small dataset containing only eight reports.
- No reporting dates available.
- No information about drug dosage or treatment duration.
- No complete medical history.
- No information about concomitant medications.
- Expectedness cannot be independently assessed using the supplied dataset alone.
- Incidence rates cannot be calculated because the exposed patient population is unknown.

## 14. Final Deliverables

The project contains:

1. Safety_Signal_Assessment.md
2. adverse_drug_reactions_sample.csv
3. README.md

**Project Status:** Safety signal assessment completed.