# Thinking Log

This log shows how I think through the project: the questions I ask, how I work through them, and what I do as a result. Results and charts are in [analysis-steps.md](analysis-steps.md).

---

## Checkpoint 1: From "I want to learn healthcare" to a project question

### Starting point
- I wanted to focus on healthcare but didn't know the basics of the US system: Medicare vs. private insurance, who pays hospitals, what CMS is.
- A sample portfolio project I looked at drew conclusions from synthetic (randomly generated) data. That showed me tool skills aren't enough; I need domain knowledge to ask good questions.

### How I learned the basics
- Built a news habit (Healthcare Brew, Healthcare Dive) and asked "why?" about anything I didn't understand.
- Worked from a news article to how the system fits together: payers, providers, and how money flows between them.
- Chose real public data (CMS Provider Data Catalog, healthdata.gov) over synthetic Kaggle data.

### Questions I asked
- **Should I start from a problem or a question?** → A good analysis question is specific, answerable with data, and tied to a decision.
- **If hospitals are penalized, don't patients end up paying more?** → The hospital absorbs the penalty. Indirect effects are possible (cutting services, raising prices for private insurers).
- **Is readmission a fair measure? A patient can come back for many reasons.** → This is the main criticism of the program. Readmission is a proxy for quality, not a direct measure.
- **If a patient comes back, doesn't that mean they liked the hospital? Shouldn't the measure be going to a different hospital?** → These returns are unplanned, usually through the ER, so they aren't a customer choice. CMS already counts returns to any hospital against the first one.
- **Can patients choose any hospital, like in Korea?** → It depends on the insurance network.

### How the question narrowed
1. Healthcare news → readmission penalties
2. Doubt: is readmission a fair way to judge a hospital?
3. "How can we tell whether a hospital is doing well?" → too broad
4. "Does the program work?" → needs cause-and-effect analysis beyond this project, so I dropped it
5. Final: **Does the HRRP penalty accurately reflect hospital quality in Texas?**
6. The main question alone can't be answered (accurate compared to what?), so I added two sub-questions that define how to test it: agreement with other quality measures, and patient mix.

### Thinking about response bias
- Concern: patient survey scores might be biased; for example, patients with limited choice might rate differently.
- I can't remove this bias with hospital-level data, so I decided to use triangulation: compare the penalty with both survey-based and record-based measures, and trust conclusions where they agree.
- Open question, not tested: does limited hospital choice change how patients rate their stay?

---

## Checkpoint 2: Exploring the data (Steps 1 and 2)

### Questions I asked
- **Which hospitals should be in the analysis at all?** → Not all 470 Texas hospitals. The program only applies to general acute care hospitals, so I narrowed the group before analyzing anything.
- **What do the Expected and Predicted readmission rates mean?** → Expected: what an average hospital would get with the same patients. Predicted: what this hospital gets, with chance swings smoothed out. The ratio compares the two, so the remaining difference is the hospital itself.
- **Someone had to set these rules and organize a lot of data to build them.** → The measures were built for CMS by a Yale research team (CORE) from millions of Medicare records.
- **Is a ratio of 1.02 good or bad? It depends on how other hospitals score.** → A number needs context. I looked at the spread of ratios across Texas hospitals instead of judging one value alone. CMS does the same: it compares each hospital with the median of its peer group.
- **Do the two files list the same hospitals?** → Not exactly. I checked which hospitals appear in both before combining them.

### How I worked
- Explored both files in Google Sheets with filters and pivot tables to answer the questions by hand.
- Turned the same steps into a Python notebook so the numbers can be checked and re-run.
- Made charts to see the scope of the data and the spread of the ratios.

### Mistakes I caught
- Counted the header row as a hospital (twice, in different ways). Now I check whether a count includes the header.
- Temporary filter views replaced each other, so one set of counts was nationwide instead of Texas. Now I keep all column filters in one view.

### Decisions
- Analyze Texas acute care hospitals that appear in both files.
- Note that the readmission data is from the fiscal 2026 program, not 2027.
- Move penalty amounts and the low-income patient share (dual proportion) to Step 6, where they are needed.

---

## Checkpoint 3: Combining the data, the first comparison, and checking it (Steps 3 to 5)

### Questions I asked
- **How do I turn six condition rows into one readmission number per hospital?** → Options were the average ratio, the number of conditions above 1, or the actual penalty. I chose the actual penalty, because my question is about the penalty itself.
- **Should other hospital features count, like the birthing-friendly designation? In my work at a dermatology clinic, service matters a lot. Does it not matter in hospitals?** → It does matter, and it is already in the plan: the patient survey (HCAHPS) is the service measure. The birthing-friendly designation is about maternity programs, which has nothing to do with the six HRRP conditions, so I left it out. Rule I took from this: include a column only if I can say why it relates to the question.
- **Why these three quality measures?** → They look at quality from different angles and different sources: deaths (records), patient experience (survey), and an overall score (a mix). Thinking this through showed a problem: the CMS overall star rating already includes readmissions, so part of its agreement with the penalty is built in.
- **What does "combining" actually do, and why are there 268 hospitals?** → Matching rows across files by hospital ID, like matching customers across spreadsheets. The penalty file decides who is in the table, and the other files fill in what they have.
- **Why reshape the death and survey files first?** → They have one row per hospital per measure. Joining them directly would copy each hospital's information many times, so the needed measures became columns first (a pivot).
- **Do I need SQL for this?** → No, Python or XLOOKUP can do the same matching. XLOOKUP is a join one column at a time. I chose SQL because it joins whole tables at once and is the skill analyst roles ask for.

### What the results taught me
- Patient survey response rates are low (median 17%), which backed up my response-bias concern with data.
- "Not penalized" did not mean "good": many of those hospitals were too small to be judged. Comparing all hospitals would have compared small hospitals with large ones, so I repeated the comparison with hospitals large enough to judge.

- Step 4 only answered Sub-question 1, and its strongest result came from the patient survey. Before moving on, I wanted to check whether that result holds up, so I tested the response-bias concern I raised at the start.
- The survey result held up only partly: hospitals where more patients answer get higher scores, and once response rate is held constant, the gap between penalized and unpenalized hospitals gets smaller. Raising the concern early is what made this check possible.

### Decisions
- Use the actual penalty, not an average of ratios.
- Use the hospital-wide death rate as the main death measure, because it covers 96% of hospitals.
- Compare hospitals with at least 3 eligible conditions so both groups can be judged fairly.
- Keep Texas-only versions of the large CMS files in the repository.
- Treat the survey agreement as real but modest, and report it next to the record-based results rather than on its own.
