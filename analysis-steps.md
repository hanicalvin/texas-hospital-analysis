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

---

## Step 5: Can the patient survey result be trusted?
**Data:** the combined table (survey score, response rate, completed surveys)

The patient survey was the strongest sign of agreement in Step 4, but the median response rate is 17%, so the result could partly reflect who answered (response bias).

- Hospitals with few surveys are not the issue: CMS only publishes survey scores for hospitals with enough completed surveys (the fewest among Texas hospitals with a score is 104).
- Response rate and survey score move together strongly (correlation 0.50): hospitals where more patients answer get higher scores. The direction is unclear; more satisfied patients may simply be more willing to answer.
- Penalized hospitals have slightly lower response rates (median 16% vs 19% among hospitals large enough to judge), though this difference could still be chance.

![Response rate vs survey score](images/07_response_rate_vs_score.png)

- Comparing hospitals with similar response rates (a regression that holds response rate constant), the survey gap shrinks:

| Hospitals | Survey gap (penalized minus not) | Gap at the same response rate | Still unlikely to be chance? |
|---|---|---|---|
| Large enough to judge (167) | -2.0 points | -1.4 points | Yes (p = 0.03) |
| All with a survey score (212) | -2.2 points | -0.9 points | No (p = 0.11) |

- **Triangulation:** the survey (opinion) says penalized hospitals are somewhat worse; the records (deaths, patient safety) mostly do not.

**What this means for Sub-question 1:** the agreement between the penalty and patient experience is real but smaller than it first looked, and record-based outcomes do not back it up. The penalty reflects part of quality, mainly how patients experience their stay.

**Notebook:** [04_response_bias.ipynb](notebooks/04_response_bias.ipynb)

---

## Step 6: Is the penalty about who the hospital treats?
**Data:** HRRP Supplemental Data File (low-income share, peer groups, readmission ratios), Hospital General Information (ownership, county), CDC PLACES county data

**Patient mix measure:** the share of a hospital's Medicare stays where the patient also has full Medicaid (the "dual proportion", a sign of low income). CMS sorts hospitals into 5 peer groups by this share and compares each hospital only with its own group.

- **Low-income patients raise readmission ratios a little.** Hospitals with more low-income patients have slightly higher readmission ratios (correlation 0.18).
- **But the penalty does not follow patient mix.** Among hospitals large enough to judge, penalized and unpenalized hospitals have the same low-income share (16.7% vs 16.8%), and penalty size is unrelated to it. Peer group 5, with the most low-income patients, has the lowest median penalty (0.04%). The peer-group rule largely cancels out the effect.
- Across all hospitals, unpenalized hospitals seemed to have fewer low-income patients (12% vs 17%), but that came from small hospitals, the same issue as in Step 4.

![Peer groups](images/08_peer_groups.png)

| Peer group | Hospitals | Low-income share | Avg readmission ratio | Share penalized | Median penalty |
|---|---|---|---|---|---|
| 1 (fewest) | 72 | 11% | 0.999 | 88% | 0.24% |
| 2 | 55 | 17% | 1.004 | 89% | 0.39% |
| 3 | 19 | 21% | 1.002 | 84% | 0.38% |
| 4 | 17 | 26% | 1.018 | 94% | 0.27% |
| 5 (most) | 9 | 35% | 1.011 | 78% | 0.04% |

- **County health does not explain it either.** Using CDC PLACES, each hospital was matched to its county's rates of heart disease, COPD, diabetes, obesity, smoking, poor health, uninsurance and disability. Penalized and unpenalized hospitals sit in counties with the same rates, and none of these is related to readmission ratios or penalties (all correlations between -0.06 and 0.06).

![County health](images/09_county_health.png)

- **Ownership:** for-profit hospitals are penalized most often (95%) and most heavily (median 0.41%), but the difference across ownership types is borderline (p = 0.06) and the groups are small.

**What this means for Sub-question 2:** in Texas, the penalty is not mainly about who hospitals treat, whether measured by patient income or by county health. Limits: county data describes the area, not the actual patients; many hospitals share a county (64 counties for 172 hospitals); social-needs measures such as transportation are not available for Texas in CDC PLACES.

**Notebook:** [05_patient_mix.ipynb](notebooks/05_patient_mix.ipynb)

---

## Step 7: The answer

### Final answer
**In Texas, Medicare's readmission penalty neither identifies worse hospitals nor punishes hospitals for serving poor patients. It is a narrow measure that almost every hospital fails.**

| Test | What we would expect | What we found |
|---|---|---|
| Sub-question 1: Do penalized hospitals look worse on other quality measures? | If the label is accurate, yes | **Mostly no.** Death rates and patient safety are the same. Patient reviews are slightly worse (about 2 points out of 100, 1.4 once response rate is accounted for). The overall star rating is lower, but it already includes readmissions. |
| Sub-question 2: Is the penalty driven by who hospitals treat? | If the label is unfair, penalized hospitals would have poorer or sicker patients | **No.** Penalized and unpenalized hospitals have the same share of low-income patients (16.7% vs 16.8%) and sit in equally healthy counties. Poorer patients raise readmissions a little, but CMS's peer groups cancel this out. |
| How well does the label separate hospitals? | A useful label would split hospitals into clearly different groups | **Barely.** 71% of Texas hospitals are penalized, and 88% of those large enough to judge. |

### So what
- **"Penalized" does not mean "bad hospital."** Patients, families and reporters should not read the penalty as a quality grade.
- **The old complaint is mostly fixed.** Critics argued the penalty punishes hospitals for serving poor patients. In Texas, the peer-group rule CMS added largely handles this.
- **The bigger issue is that the label says little.** When almost every hospital is penalized and the penalty does not track deaths or safety, it cannot tell good hospitals from bad ones. Hospital leaders should treat it as a readmission problem to manage, not a verdict on their overall quality.

### Dashboard (Power BI)
One page that tells the same story: the share of hospitals penalized, penalized vs unpenalized hospitals on patient survey, death rate and patient safety (Sub-question 1), and readmission ratio vs penalty by peer group (Sub-question 2), plus a searchable hospital list. Filters switch between all 268 hospitals and the 172 large enough to judge, and by ownership type. Penalized hospitals are always blue and unpenalized hospitals orange, and each chart title states its finding.

![Power BI dashboard](images/10_powerbi_dashboard.png)

Built in the Power BI service from [texas_hospitals_dashboard.xlsx](dashboard/texas_hospitals_dashboard.xlsx). A free Power BI account cannot share a live report, so the dashboard is shown here as a screenshot.

### Limitations
- Correlation, not causation: the data is one snapshot, so it cannot show whether penalties make hospitals improve.
- Texas only, and only the six conditions HRRP covers.
- The measures cover different time periods (readmissions 2021-2024, deaths 2022-2025, patient survey 2025).
- Patient survey response rates are low (median 17%), and hospitals with higher response rates get higher scores.
- The CMS overall star rating partly includes readmissions, so its agreement with the penalty is partly built in.
- Many unpenalized hospitals are too small to be judged, so most comparisons use the 172 hospitals large enough to judge, leaving only 21 unpenalized hospitals.
- Patient mix is measured by low income and county health; county data describes the area, not the actual patients, and social needs such as transportation are not available for Texas.
