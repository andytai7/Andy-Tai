---
layout: page
title: "Machine Learning for Overdose Risk Prediction (RAMP)"
description: "Overdose risk prediction models for clinical decision support, funded by Health Canada (RAMP project)"
img: assets/img/project_1_banner.png
importance: 5
category: research
---

The opioid overdose crisis in British Columbia has claimed thousands of lives every year since 2016. Care for people at risk is still often fragmented and reactive. Millions of health records hold patterns that conventional statistical methods cannot detect, clinicians need risk estimates at the point of care rather than retrospective analyses, and uniform interventions do not account for individual risk profiles.

As Co-Investigator on the **Risk Assessment and Management Platform (RAMP)**, a CAD 1,407,790 Health Canada Substance Use and Addictions Program project (2019-2024), I developed the machine learning models at RAMP's core, using the **BC Provincial Overdose Cohort** (2015-2019), which covers 36,679 overdose cases and population controls:

- **Data engineering:** Processing multi-source health records, handling missing data, and addressing severe class imbalance
- **Model development:** Random Forest, XGBoost, and Support Vector Machine classifiers
- **Performance:** 91.12% AUROC for general overdose prediction, separating overdose cases from population controls ([preprint](https://doi.org/10.21203/rs.3.rs-7380471/v1))

**Interactive demonstration:** the overdose risk classifier is deployed as a [live web application](https://andytai7-odclassifiers.hf.space).

<iframe src="https://andytai7-odclassifiers.hf.space" frameborder="0" width="100%" height="450"></iframe>

## Key findings

- **Protective factors:** Opioid Agonist Therapy (OAT) was consistently associated with lower overdose mortality
- **Risk factors:** Polysubstance use, co-occurring mental health disorders (particularly depression), and cardiovascular conditions were associated with higher risk
- **Interaction effects:** The combination of OAT adherence and mental health status is informative on its own, which suggests that treatment planning has to consider both together

## Outcomes and next steps

Health Canada funding concluded in 2024 with the prediction platform and the clinical decision support architecture delivered. The next steps I see for this work are causal inference for treatment optimization, real-time multimodal data integration (wearables, patient-reported outcomes, and social determinants), algorithmic fairness across demographic groups, and implementation science for clinical translation.

The [dissertation and related publications](/Andy-Tai/publications/) provide the background for this work, including our reviews of [machine learning in the opioid overdose crisis](https://doi.org/10.1002/wics.70008) and [clinical decision support in addiction care](https://doi.org/10.1111/jep.14069).
