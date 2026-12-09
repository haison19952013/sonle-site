---
title: "Job Fit Advisor: enforcing approval in code, not in prompts"
date: 2026-12-09
permalink: /posts/2026/12/approval-enforced-in-code/
excerpt: "Notes on the design of a multi-agent CV-to-job fit ranker, where the interesting part is the tool harness."
tags:
  - agents
  - google-adk
  - ai-safety
---

[Job Fit Advisor](https://github.com/haison19952013/job-fit-advisor) is a multi-agent system built with Google ADK. A candidate uploads a CV and one or more job postings and gets a ranked fit report, with scores for skills, experience and education, and every claim quoted from the CV.

Job matching is the vehicle. The point of the project is the **harness** around the agents.

## Six checks on every tool call

Every tool call passes six steps: schema, user authentication, scopes, rate limit, audit log, and execution. An agent cannot skip a step by being persuaded to.

## Approval lives in code

Anything with a side effect, such as sending an application email, needs the user's approval, and that rule is enforced in code and not in the prompt. In the demo, the user claims they already approved the send. The agent still only prepares a draft, and nothing is sent until the user clicks the approve button.

## What was measured

All numbers come from 3 synthetic CVs and 24 labelled pairs:

- Pairwise ranking accuracy was 0.97 for the system, 0.71 for a keyword baseline and 0.50 for random.
- The attack suite blocked 18 of 18 attacks, with 0 of 59 sends happening without approval.
- The scorer varies by up to 12 points on one pair between identical runs (about 3 on average).

These are small, synthetic and self-written tests, so they show the design works as intended and not that it is production-ready. The project's README lists the limits in more detail.
