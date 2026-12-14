# Full portfolio and research background

Matthew Jeans, PhD, PMP

**Quantitative research scientist with a PhD in Nutritional Sciences and PMP certification, working across nutrition, public health, education, and program evaluation.**

I turn complex data into evidence that is transparent enough to audit and practical enough to use. My work emphasizes explicit research questions, defensible estimands, visible data-quality and model diagnostics, reproducible workflows, and clear boundaries between descriptive, predictive, associational, and causal claims.

## Selected work samples

[Explore the portfolio by role: nutrition, biostatistics, machine learning, evaluation, analytics, or research leadership](PORTFOLIO.md).

- **Published nutrition research:** [TX Sprouts: unprocessed and ultra-processed food consumption](https://pmc.ncbi.nlm.nih.gov/articles/PMC10375509/). As first author, I analyzed dietary recalls in Stata and prepared the figures for this 16-school randomized trial. The analysis accounted for students clustered within schools.
- **Stata data management:** [Open the enrollment and service-revision do-file](https://github.com/mjeans/administrative-data-pipeline/blob/main/examples/stata-enrollment/stata_data_management_sample.do) · [See the worked examples](https://github.com/mjeans/administrative-data-pipeline/tree/main/examples/stata-enrollment). The synthetic sample reconciles overlapping enrollment periods and corrected visits, distinguishing zero use from incomplete reporting.
- **Program leadership:** [Decision memo: two sites are missing second dietary recalls](https://github.com/mjeans/research-project-management-toolkit/blob/main/examples/nutrition-evaluation/second-recall-decision.md). A fictional six-site pilot shows how I would distinguish a reporting delay from an access problem, assign follow-up, and decide whether to continue a scheduling change.
- **Machine learning and education:** [Executed predictive-modeling case study](https://github.com/mjeans/student-success-predictive-modeling/blob/main/outputs/report.md) · [Scoring-input monitoring](https://github.com/mjeans/student-success-predictive-modeling/blob/main/outputs/input-monitoring-report.md). A synthetic example with temporal validation, calibration, subgroup audits, and controlled failure drills for malformed or shifted inputs.

## Featured projects

### [NHANES Nutrition Survey Analysis](https://github.com/mjeans/nhanes-nutrition-survey-analysis)

**Public health, nutrition, and biostatistics.** A reproducible Python analysis of deidentified NHANES 2017–2018 public-use dietary data. It demonstrates two-day dietary measurement, complex-survey weighting and domain estimation, Taylor-linearized uncertainty, missing-data reporting, descriptive regression, unit tests, deterministic outputs, and scheduled validation.

The [R/tidyverse companion](https://github.com/mjeans/nhanes-nutrition-survey-analysis/tree/main/tidyverse) independently reproduces the 12-row nutrient-density table from the public files with dplyr, tidyr and survey. A ggplot2 figure shows the estimates and confidence intervals by age and sex.

[Executed analysis and sensitivity report](https://github.com/mjeans/nhanes-nutrition-survey-analysis/blob/main/outputs/report.md) · [Methods and limitations](https://github.com/mjeans/nhanes-nutrition-survey-analysis/blob/main/docs/methods.md)

### [Nutrition and Machine Learning](https://github.com/mjeans/public-health-methods-lab/tree/main/projects/nutrition-machine-learning)

**Nutritional sciences meets predictive modeling.** A self-contained project in the Public Health Methods Lab using real NHANES public-use data. It compares elastic net, random forest, and gradient boosting with training-only preprocessing, PSU-grouped cross-validation, separate-cycle testing, paired uncertainty, subgroup diagnostics, and reproducible scientific figures.

[Executed benchmark](https://github.com/mjeans/public-health-methods-lab/blob/main/projects/nutrition-machine-learning/outputs/report.md) · [Model card and use boundaries](https://github.com/mjeans/public-health-methods-lab/blob/main/projects/nutrition-machine-learning/docs/model-card.md)

### [Administrative Data Pipeline](https://github.com/mjeans/administrative-data-pipeline)

**Evaluation analytics and messy multi-source data.** A reproducible R and Stata workflow that standardizes, deduplicates, joins, and audits synthetic enrollment, service, outcome, and site data. Reviewers can inspect the quality rules, data dictionary, audit trail, tests, and continuous-integration checks.

[Executed before/after audit](https://github.com/mjeans/administrative-data-pipeline/blob/main/outputs/report.md) · [Data dictionary](https://github.com/mjeans/administrative-data-pipeline/blob/main/docs/data-dictionary.md) · [Quality rules](https://github.com/mjeans/administrative-data-pipeline/blob/main/docs/quality-rules.md)

### [Student Success Operations Dashboard](https://github.com/mjeans/student-success-operations-dashboard)

**SQL, business intelligence, and decision support.** A tested analytics workflow with a SQL metric layer, dimensional model, reproducible Python-generated data, Power BI-ready measures, dashboard previews, implementation-risk monitoring, and an executive decision memo.

[Current dashboard preview](https://github.com/mjeans/student-success-operations-dashboard/blob/main/assets/executive-dashboard.svg) · [Metric definitions](https://github.com/mjeans/student-success-operations-dashboard/blob/main/docs/metric-definitions.md) · [Decision memo](https://github.com/mjeans/student-success-operations-dashboard/blob/main/docs/decision-memo.md)

## Additional portfolio projects

### Public health and quantitative methods

| Project | What it demonstrates |
|---|---|
| [Transplant-Free Survival in the Mayo PBC Trial](https://github.com/mjeans/survival-analysis-pbc) | Reanalysis of 312 randomized participants in R: Kaplan–Meier curves, restricted mean survival time, Cox regression, proportional hazards diagnostics and competing risks |
| [Public Health Methods Lab](https://github.com/mjeans/public-health-methods-lab) | Synthetic nutrition, surveillance, outbreak, and survival methods, plus a self-contained real-data nutrition ML benchmark with separate validation |
| [Nutrition epidemiology case study](https://github.com/mjeans/public-health-methods-lab/blob/main/docs/nutrition-case-study.md) | Two-day dietary-recall averaging, energy-adjusted fiber and sodium density, completeness reporting, descriptive group contrasts, uncertainty, and measurement-error boundaries |
| [Quasi-experimental program evaluation](https://github.com/mjeans/quasi-experimental-program-evaluation) | Propensity-score matching and weighting, common-support and balance diagnostics, clustered inference, regression adjustment, and sensitivity across estimators |
| [Multilevel outcomes analysis](https://github.com/mjeans/multilevel-outcomes-analysis) | Three-level longitudinal modeling, variance decomposition, random effects, contextual variation, interactions, and residual diagnostics |
| [Structural equation modeling](https://github.com/mjeans/structural-equation-modeling) | Confirmatory factor analysis, measurement invariance, FIML, latent-variable mediation, model diagnostics, and careful noncausal interpretation |

### Data systems, analytics, and project delivery

| Project | What reviewers can inspect |
|---|---|
| [Evaluation data-quality toolkit](https://github.com/mjeans/evaluation-data-quality-toolkit) | Data contracts, domain/range and cross-field rules, issue-level audit output, reusable SQL checks, and continuous integration |
| [Student success predictive modeling](https://github.com/mjeans/student-success-predictive-modeling) | Temporal validation, calibration, capacity-aware thresholds, subgroup diagnostics, model cards, and human-review controls |
| [SQL analytics case study](https://github.com/mjeans/sql-analytics-case-study) | CTEs, window functions, cohorts, anomaly review, tested outputs, metric documentation, and decision-ready interpretation |
| [Research project-management toolkit](https://github.com/mjeans/research-project-management-toolkit) | Project charters, evaluation plans, work plans, risk and stakeholder registers, stage gates, change control, issue templates, and automated template validation |

## Selected nutrition scholarship

In addition to the featured [first-author TX Sprouts analysis of food processing](https://pubmed.ncbi.nlm.nih.gov/37116658/), selected studies include:

- [Breakfast consumption in low-income Hispanic elementary school-aged children](https://doi.org/10.3390/nu12072038) — first-author cross-sectional study of anthropometric, metabolic, and dietary parameters
- [Impact of a school-based gardening, cooking, and nutrition intervention on diet intake and quality](https://pubmed.ncbi.nlm.nih.gov/34578959/) — TX Sprouts cluster randomized controlled trial
- [Design and participant characteristics of TX Sprouts](https://pmc.ncbi.nlm.nih.gov/articles/PMC7587328/) — intervention design and cohort profile

My persistent researcher identifier is [ORCID 0000-0002-1140-3185](https://orcid.org/0000-0002-1140-3185). The complete public publication list is available through [My NCBI Bibliography](https://www.ncbi.nlm.nih.gov/myncbi/matthew.jeans.1/bibliography/public/), with an additional profile on [ResearchGate](https://www.researchgate.net/profile/Matthew-Jeans-3).

## How I work

- **Start with the decision and estimand.** Define the population, comparison, outcome, time window, and interpretation before fitting a model.
- **Make validity visible.** Surface missingness, data quality, balance, calibration, clustering, uncertainty, subgroup behavior, and model assumptions.
- **Build for reproduction.** Use deterministic synthetic data, executable workflows, tests, continuous integration, data dictionaries, and saved reference outputs.
- **Communicate limits clearly.** Separate descriptive, predictive, associational, and causal claims; keep privacy and responsible-use constraints close to the results.

## Methods and tools

**Methods:** dietary recall analysis, complex-survey analysis, surveillance rates, direct standardization, cohort measures, time-to-event analysis, supervised machine-learning evaluation, quasi-experimental designs, causal inference, longitudinal and multilevel models, measurement models, missing-data methods, uncertainty, and sensitivity analysis  
**Analysis:** Stata (advanced); R (working proficiency); Python (portfolio workflows); SQL (foundational, including AWS Athena extracts and portfolio projects)  
**Data and reporting:** Power BI (basic); reproducible Quarto reporting; limited Tableau and Snowflake exposure  
**Delivery:** Git, GitHub Actions, automated tests, data contracts, model cards, decision memos, and research governance  
**Project leadership:** PMP-certified project leadership, research operations, stakeholder engagement, scope management, and risk management

## Portfolio standards

Portfolio projects use either deterministic synthetic records or explicitly documented deidentified public-use data. No client, student, patient, protected health information, restricted records, or row-level public-use files are republished. Each project is designed to expose the full workflow—assumptions, code, quality checks, outputs, interpretation, and limitations—rather than only a polished final chart.

[LinkedIn](https://www.linkedin.com/in/matthewjeans/) · [ORCID](https://orcid.org/0000-0002-1140-3185) · [My NCBI Bibliography](https://www.ncbi.nlm.nih.gov/myncbi/matthew.jeans.1/bibliography/public/) · [ResearchGate](https://www.researchgate.net/profile/Matthew-Jeans-3)

[Back to the concise profile](README.md) · [Role-based review guide](PORTFOLIO.md)
