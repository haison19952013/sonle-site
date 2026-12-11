---
layout: archive
title: "Resume"
permalink: /resume/
author_profile: true
redirect_from:
  - /cv/
  - /cv
---

{% include base_path %}

<style>
  .rs-stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: 0.75em; margin: 1.25em 0 1.75em; }
  .rs-stat { border: 1px solid var(--global-border-color); border-top: 3px solid var(--global-base-color); border-radius: 4px; padding: 0.7em 0.8em; background: var(--global-code-background-color); }
  .rs-stat b { display: block; font-size: 1.7em; line-height: 1.1; color: var(--global-base-color); }
  .rs-stat span { font-size: 0.78em; line-height: 1.3; display: block; margin-top: 0.25em; }
  .rs-skill { margin: 0.45em 0; line-height: 2; }
  .rs-skill > strong { display: inline-block; min-width: 9.5em; }
  .rs-chip { display: inline-block; margin: 0 0.25em 0 0; padding: 0 0.6em; font-size: 0.85em; line-height: 1.7; border: 1px solid var(--global-border-color); border-radius: 1em; background: var(--global-code-background-color); white-space: nowrap; }
  .rs-chip.rs-core { border-color: var(--global-base-color); font-weight: 600; }
  .rs-role { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: baseline; gap: 0 1em; margin-top: 1.6em; }
  .rs-role h3 { margin: 0; }
  .rs-when { font-size: 0.85em; opacity: 0.75; white-space: nowrap; }
  .rs-sub { margin: 0.1em 0 0.3em; font-style: italic; }
  .rs-note { font-size: 0.85em; opacity: 0.8; }
</style>

## Summary

Data scientist who turns engineering and sensor data into models people can rely on. Since 2019 I have built surrogate models, anomaly detection and forecasting pipelines, from data preparation and feature engineering through validation and hand-off to software engineers, at Akselos and in university research that led to peer-reviewed publications. Open to data science roles, and to applied machine learning or AI engineering roles.

<div class="rs-stats">
  <div class="rs-stat"><b>29x</b><span>speedup over full finite element solutions at equivalent accuracy</span></div>
  <div class="rs-stat"><b>2%</b><span>relative error forecasting underwater vehicle motion</span></div>
  <div class="rs-stat"><b>95%</b><span>accuracy identifying plastic flow in aluminum sheets</span></div>
  <div class="rs-stat"><b>2</b><span>peer-reviewed papers from applied ML research</span></div>
</div>

## Skills

<div class="rs-skill"><strong>Languages</strong>
<span class="rs-chip rs-core">Python</span><span class="rs-chip rs-core">SQL</span><span class="rs-chip">MATLAB</span></div>

<div class="rs-skill"><strong>Machine learning</strong>
<span class="rs-chip rs-core">XGBoost</span><span class="rs-chip rs-core">Ensemble learning</span><span class="rs-chip">Elastic Net</span><span class="rs-chip">Neural networks (TensorFlow)</span><span class="rs-chip">Anomaly detection</span><span class="rs-chip">Surrogate modeling</span><span class="rs-chip">Physics-informed ML</span><span class="rs-chip">Bayesian optimization</span><span class="rs-chip">Mixture density networks</span><span class="rs-chip">Autoregressive models</span></div>

<div class="rs-skill"><strong>Statistics and analysis</strong>
<span class="rs-chip rs-core">Exploratory data analysis</span><span class="rs-chip rs-core">Feature engineering</span><span class="rs-chip">Hypothesis testing</span><span class="rs-chip">Partial correlation</span><span class="rs-chip">Model validation</span></div>

<div class="rs-skill"><strong>Data and MLOps</strong>
<span class="rs-chip">MLflow</span><span class="rs-chip">Optuna</span><span class="rs-chip">DVC</span><span class="rs-chip">Docker</span><span class="rs-chip">Git</span><span class="rs-chip">ETL pipelines</span><span class="rs-chip">MySQL, SQLite, DB2</span><span class="rs-chip">Power BI</span><span class="rs-chip">Google Cloud (Colab, Compute Engine, Storage)</span><span class="rs-chip">Linux</span></div>

<div class="rs-skill"><strong>Engineering domain</strong>
<span class="rs-chip">Finite element modeling</span><span class="rs-chip">Reduced-basis methods</span><span class="rs-chip">ABAQUS</span><span class="rs-chip">FEniCS</span></div>

<div class="rs-skill"><strong>GenAI</strong>
<span class="rs-chip">LLM workflows</span><span class="rs-chip">RAG</span><span class="rs-chip">Agentic AI (Google ADK)</span></div>

## Experience

<div class="rs-role"><h3>Engineering Developer, Akselos</h3><span class="rs-when">Jul 2025 – Present</span></div>

*ML Surrogate Modeling, Thermal Profile Reconstruction*

* Led development of a surrogate model, using ensemble learning and neural networks, that reconstructs coker thermal profiles for downstream stress and bulging analyses.
* Owned the model end to end: data preparation, feature engineering, training and validation.
* Worked with software engineers on deployment and integration, mentored interns and wrote technical reports.

*Anomaly Detection, Structural Performance Management (SPM) Platform*

* Built anomaly detection and analytical workflows with XGBoost, Elastic Net and partial correlation to identify abnormal operating conditions.
* Worked with domain experts and engineers to turn structural integrity requirements into validated machine learning solutions.
* Prototyped an LLM-based workflow that turns engineering data, charts and historical trends into decision-support insights.

<div class="rs-role"><h3>Digital Development Specialist, Cathay Life Vietnam</h3><span class="rs-when">Nov 2024 – Jun 2025</span></div>

* Ran exploratory analysis on customer profiles with SQL against a DB2 database to inform AI personalization.
* Led a cross-departmental GenAI chatbot initiative: user research, requirements and an implementation roadmap agreed between business and technical teams.
* Wrote the SRS and user stories for a smooth handoff to development teams.

<div class="rs-role"><h3>Graduate Research Assistant, Pusan National University</h3><span class="rs-when">Sep 2021 – Jun 2024</span></div>

*Physics-based Digital Transformation Lab*

* Built a physics-informed neural network that forecasts Unmanned Underwater Vehicle (UUV) motions with 2% relative error (98% accuracy).
* Automated ETL on millions of rows of UUV sensor data with cron jobs, SQLite and DVC, then cleaned the data and engineered features.
* Developed a machine-learning-driven framework for certified reduced-basis models that guarantees rigorousness, rapidity and accuracy, with about 900% sharper error bounds than published methods.
* Applied multi-fidelity modeling with mixture density networks, autoregressive neural networks and Bayesian optimization to aeronautical engineering problems.
* Tracked experiments with MLflow, tuned hyperparameters with Optuna, trained on Google Cloud, and prepared Makefiles and Dockerfiles for deployment.
* Built Power BI dashboards, presented at conferences and published research papers.

<div class="rs-role"><h3>Scientific Researcher, Thu Dau Mot University</h3><span class="rs-when">Nov 2020 – Nov 2021</span></div>

*Metal Forming Research (EDPOMP project, VINIF funded), part-time and remote*

* Developed a feedforward neural network that identifies and predicts plastic flow in aluminum sheets during incremental sheet forming, with 95% accuracy, published in a peer-reviewed journal.
* Wrote a Python script that generates training data from ABAQUS finite element simulations, then ran the EDA and feature engineering.
* Presented the findings at international conferences.

<div class="rs-role"><h3>MSc Student and Graduate Research Assistant, Pusan National University</h3><span class="rs-when">Sep 2019 – Sep 2021</span></div>

* Developed a geometric parameterization scheme for certified reduced-basis analysis, 29x faster than full finite element solutions at equivalent accuracy, published in a peer-reviewed journal.
* Implemented and validated the finite element workflow in Python with FEniCS.

<div class="rs-role"><h3>Earlier roles</h3><span class="rs-when">2018 – 2019</span></div>

* **Application Engineer, Akselos** (Mar 2019 – Aug 2019): built 3D models and meshes for Reduced Basis finite element simulations and scripted data processing in Python.
* **Mechanical Design Engineer, GE3F Co.Ltd** (Sep 2018 – Mar 2019): produced 3D models and 2D manufacturing drawings for vision inspection automation systems.

## Publications

* Pham, Q. T., **Le, H. S.**, et al. (2022). A machine learning-based methodology for identification of the plastic flow in aluminum sheets during incremental sheet forming processes. *The International Journal of Advanced Manufacturing Technology*, 120, 3559-3584. [doi:10.1007/s00170-022-08698-z](https://doi.org/10.1007/s00170-022-08698-z)

## Education

* **M.S. in Aerospace Engineering**, Pusan National University, South Korea, 2019 – 2021. GPA 4.25/4.5.
* **Ph.D. studies in Aerospace Engineering**, Pusan National University, 2021 – 2024 (left before completion).
* **B.Eng. in Aerospace Engineering**, Ho Chi Minh City University of Technology, Vietnam, 2013 – 2017.

## Certifications

* RAG and Agentic AI Professional Certificate, IBM (2026)
* Certified Data Scientist, DataCamp (2025)
* Data Engineer, UniGap Institute (2025)
* TensorFlow Developer Certificate (2024)
* Applied Data Science Lab, WorldQuant University (2024)
* SQL (Advanced), HackerRank (2024)
* Google Data Analytics Specialization, Google (2023)
* Deep Learning Specialization, DeepLearning.AI (2020)

## Languages

English (professional, IELTS 6.5), Vietnamese (native)
