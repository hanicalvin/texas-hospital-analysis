# Analysis Steps

What was done at each step, the results, and the charts. The code is in [notebooks/](notebooks/), and the reasoning behind each decision is in the [thinking log](thinking-log.md).

---

## Step 1: Which Texas hospitals should be analyzed?
**Data:** Hospital General Information (CMS)

- 5,435 hospitals nationwide; 470 in Texas.
- Texas has 9 hospital types and 10 ownership types.
- HRRP only applies to general acute care hospitals, so psychiatric, critical access, children's and cancer hospitals are left out. That leaves 286 acute care hospitals.
- 280 of them also appear in the HRRP file; this is the group the project compares. 200 of those have a CMS star rating.

![Scope funnel](images/01_scope_funnel.png)

![Star ratings](images/02_star_ratings.png)

---

## Step 2: What does the readmission ratio look like?
**Data:** Hospital Readmissions Reduction Program, fiscal 2026 (July 2021 to June 2024)

- The file has one row per hospital per condition: 1,704 Texas rows = 284 hospitals x 6 conditions.
- The Excess Readmission Ratio (ERR) compares a hospital's predicted readmission rate with the rate expected for an average hospital with the same patients. Above 1 = more readmissions than expected.
- Texas ratios: 445 rows above 1, 453 below 1, none exactly 1. They range from 0.57 to 1.48 and cluster tightly around 1, so a value like 1.02 is ordinary.

![ERR distribution](images/03_err_distribution.png)

- 806 of the 1,704 rows have no ratio, mostly because the hospital had too few cases for that condition. Heart bypass surgery has a ratio for only 81 hospitals. Hospitals will be compared on different numbers of conditions, which Step 3 has to handle.

![Ratios by condition](images/04_ratio_by_condition.png)

- The two files don't list exactly the same hospitals: 6 acute care hospitals are not in HRRP, and 4 HRRP hospitals are not in the general file.

**Notebook:** [01_explore_hospitals_and_hrrp.ipynb](notebooks/01_explore_hospitals_and_hrrp.ipynb)

---

## Step 3: Combine the files into one row per hospital
**Data:** Hospital General Information; FY2026 HRRP Supplemental File (penalty, dual proportion); Complications and Deaths; Patient survey (HCAHPS)

- Penalty measure: the actual payment reduction from the HRRP Supplemental File, since the question is about the penalty itself.
- The death and survey files have one row per hospital per measure, so the measures used were pivoted into columns first (long to wide).
- The files were joined on the hospital ID with SQL. The penalty file decides which hospitals are in the table: 268 of the 286 Texas acute care hospitals. The missing 18 are mostly new or specialty hospitals without HRRP results.
- Not every hospital has every measure. Coverage of the 268: penalty and dual proportion 100%, hospital-wide death rate 96%, patient safety score 89%, patient survey 79%, CMS overall star rating 74%.
- The patient survey response rate has a median of 17%, so most patients did not answer. This supports checking results with record-based measures (Step 5).

**Notebook:** [02_combine_files.ipynb](notebooks/02_combine_files.ipynb)
**Output:** [data/processed/texas_hospitals.csv](data/processed/texas_hospitals.csv)

---

## Step 4: Do penalized hospitals also score worse on other quality measures?
**Data:** the combined table from Step 3

- 191 of the 268 hospitals were penalized (71%). Nationally the same file shows 78%, which matches the news coverage.
- **"Not penalized" often means "too small to judge."** A condition only counts toward the penalty if the hospital had at least 25 eligible patients. 27 of the 77 unpenalized hospitals had no such condition, so they could not be penalized at all.

![Eligible conditions](images/05_eligible_conditions.png)

- To compare fairly, the comparison was repeated with the 172 hospitals that had at least 3 eligible conditions (151 penalized, 21 not):

| Measure | Penalized | Not penalized | Difference likely real? (p < 0.05) |
|---|---|---|---|
| Hospital-wide death rate (lower = better) | 3.76% | 3.69% | No |
| Patient safety score (lower = better) | 0.95 | 0.97 | No |
| Patient survey score (higher = better) | 87.1 | 89.1 | Yes |
| Patient survey stars | 2.8 | 3.4 | Yes |
| CMS overall stars | 3.3 | 3.9 | Yes |

![Agreement](images/06_agreement_boxplots.png)

- Among these 172 hospitals, larger penalties go with slightly higher death rates (correlation 0.17), a weak relationship, even though the two groups' averages do not differ.
- The CMS overall star rating partly includes readmissions, so some of its agreement with the penalty is built in.

**Answer to Sub-question 1 so far: partly.** The penalty lines up with how patients experience the hospital, but not clearly with patient deaths or patient safety.

**Notebook:** [03_agreement.ipynb](notebooks/03_agreement.ipynb)
