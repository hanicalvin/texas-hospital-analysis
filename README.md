# Texas Hospital Analysis

**Does the Medicare readmission penalty accurately reflect hospital quality in Texas?**

## Background
Under Medicare's Hospital Readmissions Reduction Program (HRRP), hospitals with more 30-day readmissions than expected receive lower Medicare payments. About 80% of US hospitals are penalized for fiscal 2027 ([Healthcare Dive, "Medicare penalizes more hospitals for readmissions"](https://www.healthcaredive.com/news/hospital-readmission-reduction-program-penalties-rise-2027-cms/832473/)). Critics argue the penalty may partly reflect the kinds of patients a hospital serves (poorer, sicker patients) rather than the quality of its care.

## Main question
Does the HRRP readmission penalty accurately reflect hospital quality in Texas?

**How I'll answer it:**
1. **Agreement:** Do penalized hospitals also score worse on other quality measures (death rates, patient experience, star ratings)?
2. **Patient mix:** Or do penalized hospitals mainly differ in who they treat (poorer, sicker patients)?

## Key findings
**In Texas, Medicare's readmission penalty neither identifies worse hospitals nor punishes hospitals for serving poor patients. It is a narrow measure that almost every hospital fails.**
- **Quality:** penalized hospitals have the same death rates and patient safety scores as unpenalized ones. Their patient reviews are only slightly lower, and part of that gap is linked to survey response rates.
- **Patient mix:** penalized hospitals do not treat more low-income patients or sit in sicker counties. CMS's peer groups largely cancel out the effect of poorer patients.
- **Reach:** 71% of Texas hospitals are penalized (88% of those large enough to judge), so the label barely separates hospitals.

Full results: [analysis-steps.md](analysis-steps.md#step-7-the-answer)

![Power BI dashboard](images/10_powerbi_dashboard.png)

## Plan
| Step | What I'll do | Data (CMS unless noted) |
|---|---|---|
| 1. Scope | Decide which Texas hospitals to analyze | Hospital General Information |
| 2. HRRP performance | Explore excess readmission ratios | HRRP - Hospital |
| 3. Combine | Join the files into one row per hospital | Files from Steps 1-2, Complications and Deaths, HCAHPS |
| 4. Agreement | Compare the penalty with other quality measures | Complications and Deaths; Patient survey (HCAHPS); star ratings |
| 5. Response bias | Check results with record-based measures only | Same as Step 4 |
| 6. Patient mix | Compare the penalty with patient population and hospital type | HRRP Supplemental Data File; Hospital General Information; CDC PLACES |
| 7. Conclusion | Answer the question, state limitations, build a dashboard | All of the above; dashboard in Power BI |

Progress and results for each step: [analysis-steps.md](analysis-steps.md)

## Handling response bias
Patient experience scores come from surveys and may contain response bias. To reduce its impact, I compare the HRRP penalty against both survey-based measures (patient experience) and record-based measures (death rates), and base conclusions on where these sources agree.

## Known limitations
- Correlation, not causation
- HRRP covers only six conditions
- Readmission data is from the fiscal 2026 program (July 2021 to June 2024), not fiscal 2027
- Possible response bias in patient surveys (median response rate 17%; hospitals with higher response rates get higher scores)
- The measures cover different time periods: readmissions 2021-2024, deaths 2022-2025, patient survey 2025
- The CMS overall star rating partly includes readmissions
- Many unpenalized hospitals are too small to be judged by the program
- County health data describes the area around a hospital, not its actual patients

## Repository structure
```
analysis-steps.md  What was done at each step, with results and charts
thinking-log.md    The questions I asked and how I worked through them
notebooks/         Analysis code (Google Colab)
images/            Charts and the dashboard screenshot
dashboard/         Data file used for the Power BI dashboard
data/raw/          CMS and CDC source files (public data; Texas rows only for the largest files)
data/processed/    Combined table and results
```

## Data sources
- [CMS Provider Data Catalog](https://data.cms.gov/provider-data/): Hospital General Information; Hospital Readmissions Reduction Program; Complications and Deaths - Hospital; Patient survey (HCAHPS) - Hospital
- [CMS FY 2026 IPPS Final Rule](https://www.cms.gov/medicare/payment/prospective-payment-systems/acute-inpatient-pps/fy-2026-ipps-final-rule-home-page): Hospital Readmissions Reduction Program Supplemental Data File
- [CDC PLACES](https://www.cdc.gov/places/): County Data (GIS Friendly Format), 2025 release
- [healthdata.gov](https://healthdata.gov/)

## Tools
Google Sheets, Google Colab (Python; SQL via DuckDB), Power BI (dashboard)
