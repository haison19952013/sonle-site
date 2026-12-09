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
| [Job Fit Advisor](./Job%20Fit%20Advisor) | A multi-agent app that ranks job postings against a CV, quoting evidence for every claim. A six-step tool harness enforces human approval in code. Reached 0.97 pairwise ranking accuracy on a synthetic test set. | Google ADK, FastAPI, Next.js, Qdrant |
| [IBM RAG and Agentic AI Capstone](./IBM%20RAG%20and%20Agentic%20AI%20Capstone%20Project) | Retrieval-augmented generation and agent workflows, from a capstone course. | Python, LLMs, RAG |

## Data engineering

| Project | What it is | Stack |
|---|---|---|
| [Data Engineering Journey](./Data%20Engineering%20Journey) | A learning path through ETL, streaming, analytics engineering, and orchestration, with hands-on pipelines. | Kafka, Spark, Airflow, dbt, PostgreSQL, MongoDB |

## Forecasting and data products

| Project | What it is | Stack |
|---|---|---|
| [Stock Volatility Forecasting in Vietnam](./Stock%20Volatility%20Forecasting%20In%20Vietnam) | Collects market data, trains a volatility model, and serves predictions through an API. | Pandas, SQLite, GARCH, FastAPI |
| [Digital Rights Management](./Digital%20Rights%20Management) | A BI dashboard tracking DRM key usage, for forecasting and budgeting. | SQL, MySQL, Power BI |

## Analytics and experimentation

| Project | What it is | Stack |
|---|---|---|
| [A/B Testing: Advertising Campaign](./AB%20Testing%20Advertising%20Campaign) | Hypothesis testing on an ad campaign experiment. | Python, statistics |
| [BCG Virtual Internship](./BCG%20Virtual%20Internship) | Exploratory analysis of client and pricing data from a virtual internship. | Pandas, Jupyter |
| [Recipe Site Traffic Prediction](./Recipe_Site_Traffic_Prediction) | Predicting which recipes drive high traffic, with a written report and a presentation. | scikit-learn |

## Machine learning

| Project | What it is | Stack |
|---|---|---|
| [Fraud Detection](./Fraud%20Detection) | Exploring the PaySim mobile-money fraud dataset. | Pandas, scikit-learn |
| [Over/Under-Sampling Learning](./Over-Under-Sampling-Learning) | Notes and notebooks on handling class imbalance, including random oversampling and SMOTE. | imbalanced-learn |
| [Shop the Look Recommender](./Shop_the_Look_Recommender) | A recommender system experiment. | Python |
| [Titanic Survival Prediction](./Titanic%20Survival%20Prediction) | The classic first classification project, with EDA and modelling. | scikit-learn |

## Bots and automation

| Project | What it is | Stack |
|---|---|---|
| [Discord Bot: Job Scraping](./Discord%20Bot%20Job%20Scraping) | A Discord bot that scrapes job listings into a small lakehouse and warehouse. | Python, discord.py |
| [Discord Bot: Sample](./Discord%20Bot%20Sample) | A minimal starter bot. | Python, discord.py |

## Notes on this repo

- Each folder is self-contained. Look for its `README.md` or `description.md`.
- Projects marked "featured overview" are short pages that link to their own repositories.
- Data files are small samples or public datasets. Secrets are never committed, and `.env_template` files show the variables each bot needs.

## Contact

- GitHub: [haison19952013](https://github.com/haison19952013)

## License

[GNU General Public License v3.0](./LICENSE)
