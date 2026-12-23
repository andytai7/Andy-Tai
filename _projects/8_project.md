---
layout: page
title: "Ring of FHIR"
description: "A prototype that lets an AI agent answer questions about groups of patients in clinical data and returns totals instead of patient records"
img: assets/img/project_fhir.jpg
importance: 3
category: research
---

Clinical data in FHIR, a standard format for health records, is hard to query. One question can span many linked resource types, coding systems, and date fields. **Ring of FHIR** is a prototype that lets a researcher ask such a question in plain language and get an answer that can be checked.

I lead the project and co-develop its server, `fhir-cohort-mcp`, with colleagues at IKIM, University Hospital Essen. The server uses the Model Context Protocol (MCP), a standard way to give a language model access to tools.

## How it works

- **Tools instead of free queries:** the server offers 22 read-only tools for finding codes, building cohorts (groups of patients who share chosen features), running aggregate queries, choosing statistical tests by fixed rules, and drawing charts.
- **Totals instead of records:** for clinical sources the server is designed to return aggregates only, with small groups suppressed. Synthetic sources can also return sample records for development. This guards against accidental leaks, and it is not a defence against a deliberate attacker.
- **A person in the loop:** in a local demo, a chat agent uses the tools to answer cohort questions, and the user approves each tool call.

## Status

The prototype has been demonstrated on synthetic data: a synthetic clinic and a local FHIR server. Use on hospital records would need access and ethics approval.
