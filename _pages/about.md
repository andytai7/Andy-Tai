---
layout: about
title: About
permalink: /
description: Postdoctoral researcher at IKIM (University Hospital Essen) and the Kamp Lab, working on federated and privacy-preserving machine learning for medicine.
subtitle: >
  Postdoctoral Researcher, <a href="https://mml.ikim.nrw/authors/andy-man-yeung-tai/">Institute for Artificial Intelligence in Medicine (IKIM)</a>, University Hospital Essen, and <a href="https://mlai-cs.relaunch.tu-dortmund.de/people/andy-man-yeung-tai/">Kamp Lab, Lamarr Institute / TU Dortmund University</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Essen, Germany</p>
    <div class="profile-cta-group">
      <a class="profile-cta-btn profile-cta-btn--primary" href="/Andy-Tai/assets/pdf/cv.pdf" target="_blank" rel="noopener noreferrer">Full CV (PDF)</a>
      <a class="profile-cta-btn" href="/Andy-Tai/assets/pdf/resume.pdf" target="_blank" rel="noopener noreferrer">1-Page Resume</a>
    </div>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: false # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: true
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I work on federated and privacy-preserving machine learning for medicine: methods that let a clinical model learn from data held at many hospitals and clinics without any of them releasing patient records. The interesting problems are the ones that constraint creates, namely how much the sites have to communicate, what the privacy guarantee actually protects against, and whether a model trained this way holds up when the sites disagree.

I am jointly supervised by Prof. Jens Kleesiek (IKIM) and Prof. Michael Kamp (Kamp Lab). This winter I also co-develop course materials for _Data Science and Python_ at TU Dortmund University with Frederic Jonske.

<div class="research-pillars">
  <a class="research-pillar-card" href="/Andy-Tai/projects/3_project/">
    <span class="research-pillar-tag">Federated learning</span>
    <span class="research-pillar-title">FLIP-IT</span>
    <p class="research-pillar-desc">Software that lets general practices train a shared model of kidney disease risk while each practice keeps its own patient records.</p>
  </a>
  <a class="research-pillar-card" href="/Andy-Tai/projects/6_project/">
    <span class="research-pillar-tag">Federated agents</span>
    <span class="research-pillar-title">Federating Agent Processes</span>
    <p class="research-pillar-desc">An ongoing project on how agent processes can be federated in the semantic space, including continual learning.</p>
  </a>
  <a class="research-pillar-card" href="/Andy-Tai/projects/8_project/">
    <span class="research-pillar-tag">Clinical data tools</span>
    <span class="research-pillar-title">Ring of FHIR</span>
    <p class="research-pillar-desc">A prototype that lets an AI agent answer questions about groups of patients in clinical data and returns totals instead of patient records.</p>
  </a>
  <a class="research-pillar-card" href="/Andy-Tai/projects/7_project/">
    <span class="research-pillar-tag">Medical imaging data</span>
    <span class="research-pillar-title">Medical VQA Data Pipelines</span>
    <p class="research-pillar-desc">A plan, with local prototypes, for making the data behind medical visual question answering reproducible.</p>
  </a>
</div>

I am open to collaborations on testing federated learning algorithms in the live healthcare clinics of [FLIP-IT](/Andy-Tai/projects/3_project/). [Write to me](mailto:man.tai@uk-essen.de) if you have an algorithm you want to test.

Before Essen I was a Postdoctoral Teaching and Learning Fellow in UBC's Master of Data Science program, where I taught [ten courses](/Andy-Tai/teaching/) to more than 550 students and co-authored _[The Regression Cookbook](/Andy-Tai/projects/5_project/)_. My PhD in Neuroscience at UBC (2024) applied machine learning to addiction psychiatry. As Co-Investigator on [RAMP](/Andy-Tai/projects/1_project/), funded by Health Canada, I built overdose risk prediction models from a provincial cohort with 36,679 overdose cases. Outside the university I work as an analyst at NAI Innovations, and I have consulted on [HAVA](/Andy-Tai/projects/2_project/), a system for detecting illegal fishing and other maritime crime.

[Write to me](mailto:man.tai@uk-essen.de) if you want to talk about federated learning, LLM agents, medical AI, or clinical decision support.
