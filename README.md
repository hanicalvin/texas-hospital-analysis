# Texas Hospital Analysis

**Does the Medicare readmission penalty accurately reflect hospital quality in Texas?**

> Status: work in progress (planning stage)

## Background
Under Medicare's Hospital Readmissions Reduction Program (HRRP), hospitals with more 30-day readmissions than expected receive lower Medicare payments. About 80% of US hospitals are penalized for fiscal 2027 ([Healthcare Dive, "Medicare penalizes more hospitals for readmissions"](https://www.healthcaredive.com/news/hospital-readmission-reduction-program-penalties-rise-2027-cms/832473/)). Critics argue the penalty may partly reflect the kinds of patients a hospital serves (poorer, sicker patients) rather than the quality of its care.

## Main question
Does the HRRP readmission penalty accurately reflect hospital quality in Texas?

**How I'll answer it:**
1. **Agreement:** Do penalized hospitals also score worse on other quality measures (death rates, patient experience, star ratings)?
2. **Patient mix:** Or do penalized hospitals mainly differ in who they treat (poorer, sicker patients)?

## Plan
| Part | What I'll do | Data (CMS unless noted) |
|---|---|---|
| 1. Scope | Select Texas hospitals | Hospital General Information |
| 2. HRRP performance | Excess readmission ratios and penalties | HRRP - Hospital; HRRP Supplemental Data File |
| 3. Agreement | Compare penalty with other quality measures | Complications and Deaths - Hospital; Patient survey (HCAHPS) - Hospital; star ratings |
| 4. Response bias | Triangulate survey-based and record-based measures | Same as Part 3 |
| 5. Patient mix | Compare penalty with patient population and hospital characteristics | Dual proportion (HRRP Supplemental Data File); Hospital General Information; CDC PLACES (optional) |
| 6. Conclusion | Answer the question and state limitations | |

## Handling response bias
Patient experience scores come from surveys and may contain response bias. To reduce its impact, I compare the HRRP penalty against both survey-based measures (patient experience) and record-based measures (death rates), and base conclusions on where these sources agree.

## Known limitations
- Correlation, not causation
- HRRP covers only six conditions
- Penalties are based on data from 1 to 3 years earlier
- Possible response bias in patient surveys

## Data sources
- [CMS Provider Data Catalog](https://data.cms.gov/provider-data/)
- [healthdata.gov](https://healthdata.gov/)

## Tools
Google Colab (Python; SQL via DuckDB), Excel, Google Sheets

## How I got here
See [thinking-log.md](thinking-log.md) for the questions and reasoning behind this project.
