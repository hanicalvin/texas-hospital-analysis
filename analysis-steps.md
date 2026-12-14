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
