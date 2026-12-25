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

I am open to collaborations on testing federated learning algorithms in the live healthcare clinics of FLIP-IT. [Write to me](mailto:man.tai@uk-essen.de) if you have an algorithm you want to test.

## How it works

Most medical AI is built by centralizing patient data. FLIP-IT does the opposite: instead of moving the data to the model, we move the model to the data. Patient records stay on a server inside each practice. What leaves the practice is model updates and summary statistics. The diagrams show how the application is built as of December 2026; for the status of the project, see the [project website](https://www.flipit-research.network/).

### Where things run

<figure class="fl-map" id="fl-map">
  <div class="fl-map-grid">
    <div class="fl-site">
      <p class="fl-zone">Inside each practice</p>
      <ol class="fl-chain">
        <li class="fl-node"><strong>Practice software</strong><span>The records of routine care</span></li>
        <li class="fl-node"><strong>Import pipeline</strong><span>Removes names and free text, and converts to FHIR</span></li>
        <li class="fl-node"><strong>FHIR server</strong><span>Pseudonymised data in a standard format</span></li>
        <li class="fl-node fl-node--app"><strong>FLIP-IT application</strong><span>Trains and tests on this practice&#39;s patients</span></li>
      </ol>
      <p class="fl-return">Risk scores go back to this practice&#39;s own FHIR server</p>
    </div>
    <div class="fl-links">
      <p class="fl-link fl-link--up"><span>Model updates and summary statistics</span><i class="fl-wire" aria-hidden="true"></i></p>
      <p class="fl-link fl-link--down"><span>Shared model</span><i class="fl-wire" aria-hidden="true"></i></p>
    </div>
    <div class="fl-server">
      <p class="fl-zone">Outside the practices</p>
      <div class="fl-node fl-node--server"><strong>Flower server</strong><span>Coordinates the run and combines the updates of all practices into one model</span></div>
      <p class="fl-never">Never receives patient rows or risk scores</p>
    </div>
  </div>
  <figcaption class="caption">Every practice runs the same setup. The application reads only the FHIR server of its own practice.</figcaption>
  <button type="button" class="fl-btn" id="fl-motion" hidden>Pause animation</button>
</figure>

### One training run, step by step

<div class="fl-run" id="fl-run">
  <ol class="fl-steps">
    <li class="fl-step" id="fl-step-1">
      <h3 class="fl-step-title"><span class="fl-step-num">1</span> Set up</h3>
      <div class="fl-step-body">
        <p class="fl-lane"><span>In each practice</span>Waits for the run. No data is read yet.</p>
        <p class="fl-lane"><span>On the server</span>Checks the settings of the run and refuses an impossible one before any practice is contacted.</p>
        <p class="fl-cross fl-cross--down"><span>Goes to the practices</span>The settings, the same for every practice.</p>
      </div>
    </li>
    <li class="fl-step" id="fl-step-2">
      <h3 class="fl-step-title"><span class="fl-step-num">2</span> Check the data</h3>
      <div class="fl-step-body">
        <p class="fl-lane"><span>In each practice</span>Builds its training data and checks which time periods the data cover, and whether there are enough patients and events.</p>
        <p class="fl-lane"><span>On the server</span>Notes who takes part, and stops the run if too few practices do.</p>
        <p class="fl-cross fl-cross--up"><span>Leaves the practice</span>Whether the practice takes part, the period covered, and patient counts, with small counts hidden.</p>
      </div>
    </li>
    <li class="fl-step" id="fl-step-3">
      <h3 class="fl-step-title"><span class="fl-step-num">3</span> Scale alike</h3>
      <div class="fl-step-body">
        <p class="fl-lane"><span>In each practice</span>Adds up each input, for example age or the last kidney value.</p>
        <p class="fl-lane"><span>On the server</span>Works out one common scale, so that every practice measures its inputs the same way.</p>
        <p class="fl-cross fl-cross--up"><span>Leaves the practice</span>A count, a sum, and a sum of squares for each input.</p>
        <p class="fl-cross fl-cross--down"><span>Goes to the practices</span>The common scale.</p>
      </div>
    </li>
    <li class="fl-step" id="fl-step-4">
      <h3 class="fl-step-title"><span class="fl-step-num">4</span> Train in rounds</h3>
      <div class="fl-step-body">
        <p class="fl-lane"><span>In each practice</span>Trains from the current shared model on its own patients, then tests the new shared model on patients held out from training.</p>
        <p class="fl-lane"><span>On the server</span>Averages the updates, weighted by the number of training rows. Repeats for a few rounds, three by default.</p>
        <p class="fl-cross fl-cross--up"><span>Leaves the practice</span>Model weights (or trees, for a tree model), the number of training rows, and test metrics.</p>
        <p class="fl-cross fl-cross--down"><span>Goes to the practices</span>The new shared model.</p>
      </div>
    </li>
    <li class="fl-step" id="fl-step-5">
      <h3 class="fl-step-title"><span class="fl-step-num">5</span> Final fit</h3>
      <div class="fl-step-body">
        <p class="fl-lane"><span>In each practice</span>Calculates sums over its training rows that show how the model can still improve.</p>
        <p class="fl-lane"><span>On the server</span>Adds the sums up and takes Newton steps until the logistic regression reaches its optimum. Tree models and runs with differential privacy skip this step.</p>
        <p class="fl-cross fl-cross--up"><span>Leaves the practice</span>Sums over all training rows, never single rows.</p>
        <p class="fl-cross fl-cross--down"><span>Goes to the practices</span>The final model.</p>
      </div>
    </li>
    <li class="fl-step" id="fl-step-6">
      <h3 class="fl-step-title"><span class="fl-step-num">6</span> Keep and score</h3>
      <div class="fl-step-body">
        <p class="fl-lane"><span>In each practice</span>Keeps the final model. In a separate run, the application can calculate risk scores and write them to the practice&#39;s own FHIR server, marked as the output of a research model.</p>
        <p class="fl-lane"><span>On the server</span>Records the average result and the result of the worst-performing practice, so that no small practice is hidden inside an average.</p>
        <p class="fl-cross fl-cross--up"><span>Leaves the practice</span>Test metrics and patient counts, never a risk score.</p>
      </div>
    </li>
  </ol>
</div>

<script>
  (function () {
    var map = document.getElementById("fl-map"), motion = document.getElementById("fl-motion"), run = document.getElementById("fl-run");
    if (!map || !run) return;
    if (!window.matchMedia("(prefers-reduced-motion: reduce)").matches) {
      map.classList.add("fl-moving");
      motion.hidden = false;
      motion.addEventListener("click", function () {
        var on = map.classList.toggle("fl-moving");
        motion.textContent = on ? "Pause animation" : "Play animation";
      });
    }
    var steps = Array.prototype.slice.call(run.querySelectorAll(".fl-step"));
    var bar = document.createElement("div");
    bar.className = "fl-tabs";
    bar.setAttribute("role", "group");
    bar.setAttribute("aria-label", "Steps of a training run");
    function show(n) {
      steps.forEach(function (s, i) { s.hidden = i !== n; });
      Array.prototype.forEach.call(bar.children, function (b, i) {
        b.setAttribute("aria-pressed", i === n ? "true" : "false");
      });
    }
    steps.forEach(function (s, i) {
      var b = document.createElement("button");
      b.type = "button";
      b.className = "fl-tab";
      b.textContent = s.querySelector(".fl-step-title").textContent.trim();
      b.addEventListener("click", function () { show(i); });
      bar.appendChild(b);
    });
    run.insertBefore(bar, run.firstChild);
    run.classList.add("fl-run--tabs");
    show(0);
  })();
</script>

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
