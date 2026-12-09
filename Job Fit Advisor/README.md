# Job Fit Advisor (Fitwise)

This featured project highlights a separate repository: a multi-agent system built with Google ADK that ranks job postings against a candidate's CV, with every claim backed by a quote from the CV.

- **Repository:** [haison19952013/job-fit-advisor](https://github.com/haison19952013/job-fit-advisor)
- **Focus areas:** multi-agent design, harness engineering, LLM evaluation, and AI safety controls

## Highlights

- Scores skills, experience, and education, and returns an evidence-backed fit report
- Six-step tool harness (schema, authentication, scopes, rate limit, audit log, execution), with human approval enforced in code for side effects such as sending email
- Evaluation suite: pairwise ranking accuracy of 0.97, against 0.71 for a keyword baseline, on synthetic data
- Attack suite: 18 of 18 attacks blocked, and 0 of 59 sends without approval
- FastAPI backend, Next.js and Streamlit frontends, and a Grafana/Prometheus/Tempo/Qdrant observability stack

## Why it is featured

- Shows practical agentic AI engineering with a focus on safety, not only prompting
- Reports measured results together with their limits
- Complements the IBM RAG capstone with a hands-on multi-agent system
