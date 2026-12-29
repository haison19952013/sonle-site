---
title: "Bosch failure prediction: choosing metrics and baselines for rare failures [2/9]"
short_title: "Choosing metrics and baselines for rare failures"
series: bosch
part: 2
date: 2026-12-20
permalink: /posts/2026/12/bosch-metrics-and-baselines/
redirect_from:
  - /posts/2026/12/bosch-week-2/
excerpt: "A time-ordered split, three baselines, and why I don't report ROC-AUC when only 0.6% of parts fail."
tags:
  - machine-learning
  - manufacturing
  - bosch-production-line
---

This part sets up the evaluation: which metrics to trust, how to split the data, and what three simple baselines score. The scores are low, and I think that is the honest result.

## Why not ROC-AUC

Before touching the real data I ran a small experiment on synthetic data. I used the same model and the same signal, and changed only how rare the failures are.

![ROC-AUC stays flat at about 0.87 as failures get rarer, while PR-AUC falls from 0.87 to 0.09 and MCC from 0.57 to 0.15]({{ '/images/bosch/week2_prevalence.png' | relative_url }})

ROC-AUC stayed at about 0.87 from 50% prevalence down to 0.6%. PR-AUC fell from 0.867 to 0.092, and MCC from 0.57 to 0.15. At 0.6%, the best-MCC threshold has an accuracy of 0.991, which is lower than the 0.994 you get by calling every part a pass.

ROC-AUC counts false alarms as a share of the huge number of passes, so it can look fine while an inspector drowns in them. The headline metrics are therefore PR-AUC, MCC at a threshold chosen on validation, recall at a fixed alert rate and expected cost, always with the prevalence beside them.

## A split by time, and a surprise

I ordered parts by their first timestamp: the earliest 60% train, the next 20% validation, the last 20% test.

The failure rate is not stable. Across 20 equal-size time bins it ranges from 0.23% to 1.04%, with no clear trend. Validation has a prevalence of 0.308% and test has 0.407%. So PR-AUC can't be compared between the two, and a threshold tuned on one period meets a different failure rate in the next.

I trained on the training period of the 10% sample (75,325 parts, 5,185 failures) and scored on the full, unsampled validation and test sets.

## Three baselines

Test results, 236,616 parts, prevalence 0.407%:

| Model | PR-AUC | MCC | Recall at 1% alerts | Cost vs flagging nothing |
|---|---|---|---|---|
| Majority (all pass) | 0.0041 | 0 | n/a | 100% |
| Logistic on station counts | 0.0166 | 0.079 | 11.6% | 90.9% |
| Default XGBoost, 968 features | 0.0120 | 0.063 | 10.1% | 94.5% |

MCC uses the threshold chosen on validation. The cost assumes 10 per false alarm and 500 per missed failure. Bosch publishes no costs, so I borrowed them from the Scania truck challenge, and a different ratio could change which model looks cheapest.

The logistic model's PR-AUC is about 4 times that of a random scorer, which equals the prevalence (0.0041). It is still a small number, and every score fell from validation to test.

I can't say the logistic model beats XGBoost. It is one run, the feature sets differ, and there are only 964 test failures, so a gap of 0.0046 in PR-AUC may be noise.

## A trap in the metrics

A model that gives every part the same score showed a recall of 1.45% at 1% alerts. That was row order, not skill: with all scores tied, the "top 1%" is just whichever rows come first. The report now shows `n/a` for a model that has no ranking.

## Next

Part 3 adds features for each station and for timing, and finds out what the models are really using.
