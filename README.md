# Data & AI Lab

A collection of side projects where I explore data science, machine learning, data engineering, and AI agents. Some are polished tools, some are experiments, and all of them are things I built because I was curious.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-GPLv3-blue)

## Contents

- [Currently exploring: AI and agents](#currently-exploring-ai-and-agents)
- [Data engineering](#data-engineering)
- [Forecasting and data products](#forecasting-and-data-products)
- [Analytics and experimentation](#analytics-and-experimentation)
- [Machine learning](#machine-learning)
- [Bots and automation](#bots-and-automation)
- [Notes on this repo](#notes-on-this-repo)

## Currently exploring: AI and agents

| Project | What it is | Stack |
|---|---|---|
| [Job Fit Advisor](./job-fit-advisor) | A multi-agent app that ranks job postings against a CV, quoting evidence for every claim. A six-step tool harness enforces human approval in code. Reached 0.97 pairwise ranking accuracy on a synthetic test set. | Google ADK, FastAPI, Next.js, Qdrant |
| [IBM RAG and Agentic AI Capstone](./ibm-rag-agentic-ai-capstone) | Retrieval-augmented generation and agent workflows, from a capstone course. | Python, LLMs, RAG |

## Data engineering

| Project | What it is | Stack |
|---|---|---|
| [Data Engineering Journey](./data-engineering-journey) | A learning path through ETL, streaming, analytics engineering, and orchestration, with hands-on pipelines. | Kafka, Spark, Airflow, dbt, PostgreSQL, MongoDB |

## Forecasting and data products

| Project | What it is | Stack |
|---|---|---|
| [Stock Volatility Forecasting in Vietnam](./stock-volatility-forecasting-vietnam) | Collects market data, trains a volatility model, and serves predictions through an API. | Pandas, SQLite, GARCH, FastAPI |
| [Digital Rights Management](./digital-rights-management) | A BI dashboard tracking DRM key usage, for forecasting and budgeting. | SQL, MySQL, Power BI |

## Analytics and experimentation

| Project | What it is | Stack |
|---|---|---|
| [A/B Testing: Advertising Campaign](./ab-testing-advertising-campaign) | Hypothesis testing on an ad campaign experiment. | Python, statistics |
| [BCG Virtual Internship](./bcg-virtual-internship) | Exploratory analysis of client and pricing data from a virtual internship. | Pandas, Jupyter |
| [Recipe Site Traffic Prediction](./recipe-site-traffic-prediction) | Predicting which recipes drive high traffic, with a written report and a presentation. | scikit-learn |

## Machine learning

| Project | What it is | Stack |
|---|---|---|
| [Fraud Detection](./fraud-detection) | Exploring the PaySim mobile-money fraud dataset. | Pandas, scikit-learn |
| [Over/Under-Sampling Learning](./over-under-sampling-learning) | Notes and notebooks on handling class imbalance, including random oversampling and SMOTE. | imbalanced-learn |
| [Shop the Look Recommender](./shop-the-look-recommender) | A recommender system experiment. | Python |
| [Titanic Survival Prediction](./titanic-survival-prediction) | The classic first classification project, with EDA and modelling. | scikit-learn |

## Bots and automation

| Project | What it is | Stack |
|---|---|---|
| [Discord Bot: Job Scraping](./discord-bot-job-scraping) | A Discord bot that scrapes job listings into a small lakehouse and warehouse. | Python, discord.py |
| [Discord Bot: Sample](./discord-bot-sample) | A minimal starter bot. | Python, discord.py |

## Notes on this repo

- Each folder is self-contained. Look for its `README.md` or `description.md`.
- Projects marked "featured overview" are short pages that link to their own repositories.
- Data files are small samples or public datasets. Secrets are never committed, and `.env_template` files show the variables each bot needs.

## Contact

- GitHub: [haison19952013](https://github.com/haison19952013)

## License

[GNU General Public License v3.0](./LICENSE)
