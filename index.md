---
layout: default
title: CUI YI
description: Data Science Portfolio · University of Macau · reproducible analyses in Python
---

## About

I am a postgraduate student at the **University of Macau**, working on applied data analysis with
Python. My interest is in the unglamorous part of data science: framing a question so that the
answer is actually useful, controlling for leakage, and reporting what the model *cannot* do as
clearly as what it can.

Everything on this site is reproducible — every figure links back to a notebook that regenerates
it from a public dataset with fixed random seeds.

---

## Technical skills

**Languages** — Python (primary), SQL (working knowledge)

**Analysis** — pandas, NumPy, scikit-learn, SciPy

**Statistics and modelling** — exploratory data analysis, classification and regression,
cross-validation, class-imbalance handling, feature importance

**Visualisation** — matplotlib, seaborn

**Workflow** — Git and GitHub, Jupyter, virtual environments, reproducible pipelines

---

## Featured project

### Can we flag at-risk students before the final exam?

**Status:** completed · **Stack:** Python, pandas, scikit-learn, matplotlib
**Repository:** [github.com/orientxr1/data-science-project](https://github.com/orientxr1/data-science-project)

**Research question.** Schools can only help a struggling student if they know who is struggling
while there is still time to act. Using 649 secondary-school records, I asked how early a failing
student can be identified — at enrolment, after the first period grade, or only after the second —
and which factors still carry signal once grades exist.

**What the data looks like.** 15.4 % of students finish below the pass mark, and the distribution
piles up right at the boundary. That shape matters: it means a naive "everyone passes" model would
already be 84.6 % accurate, so accuracy is the wrong headline metric and every result below is
reported with ROC AUC instead.

![Distribution of final grades](images/fig1_grade_distribution.png)

**The key finding, in one chart.** Adding information over the school year lifts discrimination far
more than swapping models does. At enrolment, only background and demographic variables are
available and the model reaches an AUC of about 0.84. A single first-period grade pushes it to
0.94; the second period grade adds just 0.03 more. The practical reading is that the **first period
grade is the decision point** — screening later buys very little, screening earlier buys very
little accuracy.

![ROC curves by information cut-off](images/fig2_roc_scenarios.png)

**Findings**

- Timing beats modelling: AUC moves 0.835 → 0.939 → 0.969 across the three cut-offs, while the gap
  between logistic regression and a random forest stays within 0.02–0.04.
- Background factors are close to worthless at enrolment. Almost all signal sits in two columns:
  the school a student attends and their number of past class failures.
- At a 0.5 threshold the mid-term model catches 88 % of at-risk students, but half of its alarms are
  false — a trade-off a school can budget for, provided it is stated openly.

**Limitation.** The data covers only two schools, and the failure rate differs fourfold between them
(7.6 % versus 30.1 %). The strongest enrolment-time feature is therefore a site effect rather than a
student characteristic, and the model would need refitting — not reuse — anywhere else. The data is
also observational, so none of this supports a causal claim.

[Read the full analysis and code →](https://github.com/orientxr1/data-science-project)

---

## Data and responsible sharing

Every project here uses public, openly licensed data — the featured project uses the UCI *Student
Performance* dataset under CC BY 4.0, with attribution and citation recorded in the repository. No
personal records, credentials, API keys, or restricted datasets are published on this site or in any
linked repository.

---

## Contact

- GitHub: [@orientxr1](https://github.com/orientxr1)
- Course: CISC7204 Data Science, University of Macau
