# Texas Hospital Analysis

**Does the Medicare readmission penalty accurately reflect hospital quality in Texas?**

## Background
Under Medicare's Hospital Readmissions Reduction Program (HRRP), hospitals with more 30-day readmissions than expected receive lower Medicare payments. About 80% of US hospitals are penalized for fiscal 2027 ([Healthcare Dive, "Medicare penalizes more hospitals for readmissions"](https://www.healthcaredive.com/news/hospital-readmission-reduction-program-penalties-rise-2027-cms/832473/)). Critics argue the penalty may partly reflect the kinds of patients a hospital serves (poorer, sicker patients) rather than the quality of its care.

## Main question
Does the HRRP readmission penalty accurately reflect hospital quality in Texas?

**How I'll answer it:**
1. **Agreement:** Do penalized hospitals also score worse on other quality measures (death rates, patient experience, star ratings)?
2. **Patient mix:** Or do penalized hospitals mainly differ in who they treat (poorer, sicker patients)?

## Plan
| Step | What I'll do | Data (CMS unless noted) | Status |
|---|---|---|---|
| 1. Scope | Decide which Texas hospitals to analyze | Hospital General Information | Done |
| 2. HRRP performance | Explore excess readmission ratios | HRRP - Hospital | Done |
| 3. Combine | Join the files into one row per hospital | Files from Steps 1-2, Complications and Deaths, HCAHPS | |
| 4. Agreement | Compare the penalty with other quality measures | Complications and Deaths; Patient survey (HCAHPS); star ratings | |
| 5. Response bias | Check results with record-based measures only | Same as Step 4 | |
| 6. Patient mix | Compare the penalty with patient population and hospital type | HRRP Supplemental Data File (penalty, dual proportion); Hospital General Information; CDC PLACES (optional) | |
| 7. Conclusion | Answer the question, state limitations, build a dashboard | Tableau Public | |

## Progress

### Steps 1-2: Which hospitals, and what does the readmission ratio look like?
Of 470 Texas hospitals, only general acute care hospitals are part of HRRP. 280 hospitals appear in both data files; this is the group the project compares.

![Scope funnel](images/01_scope_funnel.png)

The Excess Readmission Ratio compares a hospital's predicted readmission rate with the rate expected for an average hospital with the same patients (above 1 = more readmissions than expected). Texas ratios range from 0.57 to 1.48 and cluster tightly around 1, so a value like 1.02 is ordinary.

![ERR distribution](images/03_err_distribution.png)

Almost half of the Texas HRRP rows (806 of 1,704) have no ratio, mostly because the hospital had too few cases for that condition. Hospitals will be compared on different numbers of conditions, which Step 3 has to handle.

Full analysis and all charts: [notebooks/01_explore_hospitals_and_hrrp.ipynb](notebooks/01_explore_hospitals_and_hrrp.ipynb)

## Handling response bias
Patient experience scores come from surveys and may contain response bias. To reduce its impact, I compare the HRRP penalty against both survey-based measures (patient experience) and record-based measures (death rates), and base conclusions on where these sources agree.

## Known limitations
- Correlation, not causation
- HRRP covers only six conditions
- Readmission data is from the fiscal 2026 program (July 2021 to June 2024), not fiscal 2027
- Possible response bias in patient surveys

## Repository structure
```
data/raw/       CMS source files (public data)
notebooks/      Analysis notebooks, one per stage
images/         Charts used in this README
thinking-log.md The questions I asked and how I worked through them
```

## How to run
Open a notebook in Google Colab, upload the CSV files from `data/raw/` with the folder icon, and set `DATA_DIR = "."` in the first code cell.

## Data sources
- [CMS Provider Data Catalog](https://data.cms.gov/provider-data/): Hospital General Information; Hospital Readmissions Reduction Program
- [healthdata.gov](https://healthdata.gov/)

## Tools
Google Sheets, Google Colab (Python; SQL via DuckDB), Tableau Public (planned)

## How I got here
See [thinking-log.md](thinking-log.md) for the questions and reasoning behind this project.
