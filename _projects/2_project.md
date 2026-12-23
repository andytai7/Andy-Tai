---
layout: page
title: "HAVA: Maritime Criminal Detection"
description: "Agentic system for detecting illegal fishing and maritime criminal behaviour, built with Clause Technology and Nautical Crime Investigation Services"
img: assets/img/project_hava.jpg
importance: 1
category: industry
---

While consulting with **Clause Technology**, in collaboration with **Nautical Crime Investigation Services (NCIS)**, I built an agentic system for detecting illegal fishing activity and maritime criminal behaviour from open-source reporting.

- **Automated ingestion:** web scraping of incident reports with NLP-based classification
- **Entity recognition:** BERT/NER pipelines for vessels, locations, and organizations, with LLM-assisted similarity de-duplication
- **Deployment:** dockerized architecture on MongoDB/PostgreSQL

On the same engagement I also developed a PDF table parsing pipeline (computer vision and OCR for complex table structures, rotated tables, multi-table pages, with image preprocessing for OCR and variable extraction/standardization).

The project builds on a capstone project on vessel trajectory analysis that I supervised with NCIS. The methods carry over directly from my clinical work: multi-source data engineering, class-imbalanced prediction, and human-in-the-loop triage.
