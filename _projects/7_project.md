---
layout: page
title: "Medical VQA Data Pipelines"
description: "Planning reproducible, containerized pipelines for medical visual question answering data at IKIM"
img: assets/img/project_vqa.jpg
importance: 4
category: research
---

Medical visual question answering (VQA) means that a model answers a question about a medical image. Training such models takes large sets of images paired with questions and answers. Our group at IKIM, University Hospital Essen, builds these from published research imaging datasets, each used under its own licence and terms.

I lead the plan to turn the group's data pipelines into containerized, reproducible workflows. I also develop question generators for the group's vision-language model pipeline.

## The plan

- **Containers:** each stage runs as a container with declared inputs and outputs, with one workflow per dataset, so that datasets can be processed independently. The design builds on a colleague's existing workflow.
- **Run records:** a record of inputs, code version, and results is kept for every dataset, so that only out-of-date stages rerun.
- **Physician review:** a documented step in which physicians check a random sample of questions. The sample is drawn with a fixed seed, so it can be reproduced.

## Status

The plan is under group review. All three parts exist as local prototypes and have not yet run on the cluster.
