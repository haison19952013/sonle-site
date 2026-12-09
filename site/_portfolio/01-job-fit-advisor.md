---
title: "Job Fit Advisor (featured)"
excerpt: "Multi-agent CV-to-job fit ranking with a safety-focused tool harness. Google ADK, FastAPI, Next.js, Qdrant."
collection: portfolio
---

A multi-agent system built with Google ADK. A user uploads a CV and one or more job postings and gets a ranked fit report, with every claim quoted from the CV.

Every tool call passes a six-step harness (schema, authentication, scopes, rate limit, audit log, execution), and actions with side effects, such as sending an email, need the user's approval, enforced in code.

On a synthetic test set it reached 0.97 pairwise ranking accuracy (0.71 for a keyword baseline) and blocked 18 of 18 attacks.

[View the repository](https://github.com/haison19952013/job-fit-advisor)
