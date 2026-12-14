# Thinking Log

This log records how I think through this project: the questions I asked, what I didn't know, what I learned, and how those changed the direction of the analysis.

---

## Checkpoint 1 (2026-12-14): From "I want to learn healthcare" to a project question

### Starting point: what I didn't know
- I decided to focus on healthcare, but I didn't know the basics of the US healthcare system: Medicare vs. private insurance, who actually pays hospitals, what CMS is, or how hospitals and doctors get paid.
- I looked at a sample healthcare portfolio project (a Power BI dashboard built on a synthetic Kaggle dataset). It was a good tool tutorial, but some of its conclusions could not hold up because the data was randomly generated. That showed me tool skills alone aren't enough; I need domain knowledge to ask good questions.

### How I learned the basics
- Built a news habit: Healthcare Brew, Healthcare Dive, Becker's, Out of Pocket, STAT.
- Read a Healthcare Brew article on hospital consolidation and state price caps (Rhode Island), then worked through how the US system fits together: payers (insurers, Medicare, Medicaid), providers (hospitals, doctors), and how money flows between them.
- Learned how hospitals and doctors get paid: claims, coding (ICD-10, CPT), Medicare's fixed rates (DRGs, RVUs), negotiated private rates, and payer mix.
- Chose real public data over synthetic Kaggle data: CMS Provider Data Catalog and healthdata.gov.
- Tool constraint: I work on a company computer, so I use Google Colab (Python, plus SQL via DuckDB), Excel, and Google Sheets.

### Questions I asked along the way
- **"Should I start from a problem or a question?"**
  A good analysis question is specific, answerable with data, and tied to a decision someone would make.
- **Article that started it:** Healthcare Dive (Oct 2026) reported that about 80% of hospitals are penalized under the Hospital Readmissions Reduction Program (HRRP) for fiscal 2027, up from 78%.
- **"Medicare is for patients, so don't patients end up paying more when hospitals are penalized?"**
  The hospital absorbs the penalty; it can't bill Medicare patients extra. Indirect effects are possible: hospitals may cut services or negotiate higher prices with private insurers (cost shifting, which economists debate).
- **"Is readmission an accurate measure? A patient could come back for many reasons."**
  This is the main criticism of HRRP. Readmission is a proxy for quality, not a direct measure.
- **"If a patient comes back, doesn't that mean they liked the hospital? Shouldn't the measure be whether they went to a different hospital?"**
  Readmissions in HRRP are unplanned returns, often through the emergency room, so they aren't a customer choice like a return visit to a clinic. CMS also counts returns to any acute care hospital, not just the same one, so the "different hospital" case is already counted against the first hospital.
- **"Can patients choose any hospital, like in Korea?"**
  It depends on insurance. Traditional Medicare allows broad choice; private plans and Medicare Advantage usually limit patients to a network.

### How the project question evolved
1. Healthcare news → HRRP readmission penalties
2. Doubt: is readmission a fair way to judge a hospital?
3. First idea: "How can we accurately tell whether a hospital is doing well?" Too broad; it's a whole research field.
4. Considered "Does HRRP work (did it reduce readmissions)?" Dropped: proving that needs nationwide cause-and-effect analysis, which is beyond this project.
5. Final question: **Does the HRRP readmission penalty accurately reflect hospital quality in Texas?**
   - Sub-question 1 (agreement): Do penalized hospitals also score worse on other quality measures?
   - Sub-question 2 (patient mix): Or do they mainly differ in who they treat?
6. Realized the main question alone can't be answered, because there is no single "true quality" number to compare against. The sub-questions define how "accurate" will be tested.

### Thinking about response bias
- Concern I raised: patient survey scores (HCAHPS) might be biased. For example, patients with limited choice of hospital might rate differently.
- With hospital-level data I can't remove this bias, so I decided to use **triangulation**: compare the HRRP penalty against both survey-based measures (patient experience) and record-based measures (death rates), and base conclusions on where they agree.
- CMS already adjusts HCAHPS scores for patient mix and survey mode; I'll use the adjusted scores.
- Considered (optional): excluding hospitals with very few surveys, and re-running the analysis with and without the survey measure.
- Open question, not tested here: does limited hospital choice change how patients rate their stay?

### Next step
- Download Hospital General Information from the CMS Provider Data Catalog and look at Texas hospitals.
