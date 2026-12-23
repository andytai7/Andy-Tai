---
layout: page
title: "Federated Learning for Medical Data (FLIP-IT)"
description: "Software that lets general practices train a shared kidney disease risk model while each practice keeps its own patient records"
img: assets/img/project_flipit.jpg
importance: 1
category: research
---

**FLIP-IT** (Federated Learning in Practice Networks) builds an infrastructure for training medical AI models directly in the outpatient practice network, general practices across North Rhine-Westphalia. The project is funded through NEXT.IN.NRW and co-funded by the European Union and the state of North Rhine-Westphalia. Project site: [flipit-research.network](https://www.flipit-research.network/).

Within FLIP-IT I develop the application, built on the [Flower](https://flower.ai/) framework, for federated training of chronic kidney disease risk models. The model estimates a patient's risk that chronic kidney disease will develop or progress.

## How it works

Most medical AI is built by centralizing patient data. FLIP-IT does the opposite: instead of moving the data to the model, we move the model to the data. Patient records stay on a server inside each practice. What leaves the practice is model updates and summary statistics. The steps below describe what the application is built to do; for the current status, see the [project website](https://www.flipit-research.network/).

<img src="{{ '/assets/img/flipit-overview.svg' | relative_url }}" class="img-fluid rounded z-depth-1 flipit-diagram" width="720" height="400" alt="Three general practices keep their patient records and train locally. Each sends a model update to a central server, which combines the updates and returns one shared model.">

1. **Prepare.** A pipeline converts practice records to pseudonymised FHIR resources (FHIR is a standard format for health data) on a server inside the practice. The application builds its features from those resources, using only what was known at each cutoff date.
2. **Check.** Before training, each practice checks which time periods its data cover and whether it has enough patients and events to take part.
3. **Train.** Each practice trains on its own records, and the server combines the updates. For logistic regression this means a few rounds of federated averaging, followed by federated Newton steps that bring the regression to its optimum.
4. **Evaluate.** The shared model is tested in each practice on patients held out from training. Results are reported for the average and for the worst-performing practice, so that no small practice is hidden inside an average.
5. **Score.** The application can write each risk score as a FHIR RiskAssessment to the practice's own server, marked as the output of a research model. The score is meant to inform the consultation; the doctor decides.

## Privacy

Keeping records in the practice is the first protection. The application supports two more, and both are options set for each run:

- **Differential privacy:** training clips each patient's contribution and adds noise, which limits how much any one patient can influence the model (patient-level DP-SGD).
- **Secure aggregation:** the server sees only the sum of the practices' updates and cannot read a single practice's update (SecAgg+).

A practice can keep its own privacy settings, which can only make a run stricter. Small patient counts are suppressed before anything leaves a practice.

## Models

The application trains logistic regression, random forests, and gradient-boosted trees, and compares them on the same held-out patients. The two privacy options work with logistic regression and with a version of the tree models in which the practices send only sums for each leaf. The standard tree models do not support them.

## The project

FLIP-IT is organized into four work packages, with legal and governance work running across all of them:

1. Data harmonisation and infrastructure, led by docport
2. The risk model for chronic kidney disease, led by IKIM
3. Staff training and a twelve-month pilot in 25 to 30 practices
4. Evaluation and publication

At the start of the project, 12 practices with more than 40 physicians were connected to FLIP-IT. The pilot is planned to begin in mid-2027 ([project website](https://www.flipit-research.network/blog/kick-off-rueckblick), November 2026). Release into practice use depends on clinical, legal, and ethical review. The broader aim is early detection of complications in chronic diseases such as diabetes, COPD, and coronary heart disease.

I work on FLIP-IT with Prof. Jens Kleesiek and Dr. Moon Kim (IKIM) and Prof. Michael Kamp (Kamp Lab, Lamarr Institute / TU Dortmund University). Dr. Nicolas Conze is project lead. Consortium partners are IKIM, [docport](https://www.docport.de/), [Flower Labs](https://flower.ai/), and the associations of statutory health insurance physicians of Westphalia-Lippe ([KVWL](https://www.kvwl.de/)) and North Rhine ([KVNO](https://www.kvno.de/)).
