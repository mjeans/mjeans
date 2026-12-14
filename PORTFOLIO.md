# A guided review of my portfolio

My work spans nutritional sciences, public health, education, quantitative evaluation, and research delivery. These routes point to the evidence behind the project summaries—not just screenshots or lists of techniques.

## Nutrition, epidemiology, and public health

Start with my [first-author TX Sprouts paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC10375509/), then inspect the [executed NHANES nutrition analysis](https://github.com/mjeans/nhanes-nutrition-survey-analysis/blob/main/outputs/report.md). The paper represents published research; the repository is a separate portfolio analysis of CDC public-use data.

**R and the tidyverse:** My [independent NHANES replication](https://github.com/mjeans/nhanes-nutrition-survey-analysis/tree/main/tidyverse) joins three CDC files with `dplyr`, reshapes paired recalls with `tidyr`, and visualizes [survey-weighted means and 95% confidence intervals](https://github.com/mjeans/nhanes-nutrition-survey-analysis/blob/main/tidyverse/outputs/nutrient-density.svg) with `ggplot2`. Python and R agree on 84 numeric cells under each of [two energy rules](https://github.com/mjeans/nhanes-nutrition-survey-analysis/blob/main/tidyverse/outputs/replication.md#sensitivity-to-a-zero-energy-day). The [correction log](https://github.com/mjeans/nhanes-nutrition-survey-analysis/blob/main/CHANGELOG.md) explains why the count of positive weights changed but the primary cohort did not. Two recall days cannot establish usual individual intake.

**Look for:** two-day dietary measurement, energy adjustment, appropriate survey weights, domain estimates, uncertainty, and explicit cohort/missingness accounting. The [Public Health Methods Lab](https://github.com/mjeans/public-health-methods-lab) complements this with synthetic age-standardization, outbreak, surveillance, survival, and nutrition examples.

**A useful review question:** What population and measurement window does an estimate represent? Two recalls are not usual intake, and descriptive associations do not identify a dietary intervention effect.

## Biostatistics and survival analysis

In [Transplant-free survival in the Mayo PBC trial](https://github.com/mjeans/survival-analysis-pbc), I ask how to count a liver transplant that happens before death. I use Kaplan–Meier curves and restricted mean survival time to compare time alive without transplant, then separate death and transplant probabilities with the Aalen–Johansen estimator.

**Look for:** the [Cox models and proportional hazards checks](https://github.com/mjeans/survival-analysis-pbc/blob/main/outputs/results.md#cox-models-over-full-follow-up) and [independent calculations](https://github.com/mjeans/survival-analysis-pbc/blob/main/tests/validate.R) that reconstruct the estimates from risk sets.

**A useful review question:** Why can two groups have nearly identical survival at five years but different average time alive without a transplant over those five years?

## Machine learning across nutrition and education

Start with the [nutrition ML benchmark](https://github.com/mjeans/public-health-methods-lab/tree/main/projects/nutrition-machine-learning) for a real-data example linking my nutritional sciences background to predictive modeling. It develops models on NHANES 2015–2016 and evaluates them on 2017–2018, comparing body/demographic measurements with and without dietary summaries.

**Look for:** an explicit feature boundary; training-only preprocessing; PSU-grouped cross-validation; weighted baselines and nonlinear alternatives; same-sample paired comparisons; uncertainty intervals; and model interpretation that does not imply causation. The [executed report](https://github.com/mjeans/public-health-methods-lab/blob/main/projects/nutrition-machine-learning/outputs/report.md) shows that the selected dietary summaries did not clearly improve the selected pipeline. This honest negative result is part of the work, not a claim that nutrition is unimportant.

**A useful review question:** Was the model chosen before the test results were inspected, and what does the test population actually represent?

### Education prediction and monitoring

The [education predictive-modeling report](https://github.com/mjeans/student-success-predictive-modeling/blob/main/outputs/report.md) follows a model from development to a later academic-year test cohort. The [input-monitoring extension](https://github.com/mjeans/student-success-predictive-modeling/blob/main/outputs/input-monitoring-report.md) then asks what happens when a scoring feed arrives with wrong units or substantially more missing data.

**Look for:** validation-only model and threshold selection, probability calibration, capacity drift, subgroup errors, a strict predictor boundary, and monitoring that separates invalid inputs from distribution changes. All student records are synthetic; this is not a claim of deployed student-risk prediction.

**A useful review question:** What must happen before a score becomes an action? A model score alone does not authorize outreach, discipline, or denial of support.

## Evaluation and quantitative research

Start with [When Methods Fail](https://github.com/mjeans/public-health-methods-lab/tree/main/projects/methods-stress-test): a new simulation study with 23 scenarios and 2,000 repetitions per scenario. It separates measurement error, missing outcomes, and clustered assignment. Inspect bias, interval coverage, Monte Carlo uncertainty, and the assumptions under which each correction succeeds or fails.

The [publication companion](https://github.com/mjeans/public-health-methods-lab/blob/main/docs/tx-sprouts-research-companion.md) links documented TX Sprouts contributions to these new teaching examples without presenting synthetic code as the original trial analysis.


- [Quasi-experimental evaluation](https://github.com/mjeans/quasi-experimental-program-evaluation/blob/main/outputs/report.md): inspect overlap and balance before effect estimates; distinguish the full ATT from the retained matched-treated subset.
- [Multilevel outcomes](https://github.com/mjeans/multilevel-outcomes-analysis/blob/main/outputs/report.md): inspect person/organization variance, time interactions, and the independent-cluster count—not just the number of repeated observations.
- [Structural equation modeling](https://github.com/mjeans/structural-equation-modeling/blob/main/outputs/report.md): review measurement invariance and solution diagnostics before structural paths. Excellent fit to data generated from the model is an implementation check, not empirical confirmation of the theory.

All three repositories use synthetic data. The substantive interpretations are demonstrations with visible assumptions, not client findings.

## Data systems, SQL, and operational decisions

Start with the [Stata enrollment and service-revision example](https://github.com/mjeans/administrative-data-pipeline/tree/main/examples/stata-enrollment), the [multisource pipeline audit](https://github.com/mjeans/administrative-data-pipeline/blob/main/outputs/report.md), and the [data-quality toolkit](https://github.com/mjeans/evaluation-data-quality-toolkit).

Then inspect [as-of cohort SQL](https://github.com/mjeans/sql-analytics-case-study/blob/main/outputs/as-of-report.md): new members should not become retention failures before their observation window has closed. The [student-success operations dashboard](https://github.com/mjeans/student-success-operations-dashboard) connects metrics to an action queue, with source-generated SVG previews and explicit decision rules.

**Look for:** grain-preserving joins, missing-versus-zero distinctions, deterministic schema recovery, temporal boundaries, tests that exercise failure cases, and traceable metrics. Dashboard previews are not presented as a tested native Power BI deployment; event-time snapshots are not ingestion-time reconstructions.

## Research leadership and delivery

The [second dietary recall decision memo](https://github.com/mjeans/research-project-management-toolkit/blob/main/examples/nutrition-evaluation/second-recall-decision.md) is a short fictional leadership exercise. It distinguishes a delayed upload from a scheduling barrier, assigns owners, and specifies when to stop or continue a small change. In the [simulated closeout](https://github.com/mjeans/research-project-management-toolkit/blob/main/examples/nutrition-evaluation/decision-log.md), the pooled result clears the threshold but one site falls short.

The surrounding toolkit supplies governance gates, work plans, risks, and requirement-to-deliverable traceability. It demonstrates how I would structure a decision, not a claim that the fictional pilot took place.

## Take a research brief into the discussion

The [three-page nutrition ML brief](https://github.com/mjeans/public-health-methods-lab/blob/main/projects/nutrition-machine-learning/output/pdf/nutrition-ml-research-brief.pdf) is generated from the frozen benchmark's aggregate evidence. It includes a study-design diagram, model comparisons, the primary paired dietary contrast, and use limitations. It is a portfolio research brief, not a peer-reviewed publication.

## Verify a claim

For any project, follow the result to its source table, then to the generating code and test. Read its reproduction commands and license. Check the latest GitHub Actions run separately: a passing workflow supports the checks it runs, not every possible scientific or operational use.

[Back to profile](README.md) · [Publications](https://www.ncbi.nlm.nih.gov/myncbi/matthew.jeans.1/bibliography/public/) · [ORCID](https://orcid.org/0000-0002-1140-3185)
