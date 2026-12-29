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

Before improving a model, I need a way to measure it that can't flatter me. This article chooses the metrics, splits the data by time, and scores three simple baselines. The scores are low, and I think that is the honest result.

## Why not ROC-AUC

ROC-AUC is a common default for this kind of problem. It is the chance that the model ranks a random failure above a random passing part, so 0.5 is guessing and 1 is perfect. To see how it behaves when failures are rare, I ran a small experiment on synthetic data. The model and the signal stayed the same, and only the failure rate changed.

![ROC-AUC stays flat at about 0.87 as failures get rarer, while PR-AUC falls from 0.87 to 0.09 and MCC from 0.57 to 0.15]({{ '/images/bosch/week2_prevalence.png' | relative_url }})

As the failure rate (called prevalence in the chart) dropped from 50% to 0.6%, ROC-AUC stayed at about 0.87. The other two metrics fell sharply: PR-AUC from 0.867 to 0.092, and MCC from 0.57 to 0.15.

The reason is what ROC-AUC counts. It measures false alarms as a share of all passing parts, and that group is huge. The score can look fine while an inspector drowns in false alarms.

So I report these instead, always next to the failure rate:

- **PR-AUC:** how many flagged parts are real failures, averaged over the ranked list. Guessing scores about the failure rate itself.
- **MCC:** the quality of the final yes/no decision, from 0 (guessing) to 1 (perfect). Its threshold is chosen on validation data.
- **Recall at 1% alerts:** the share of failures caught when only the riskiest 1% of parts can be inspected.
- **Cost:** false alarms and missed failures weighed against each other, compared with flagging nothing.

## A split by time, and a surprise

I ordered the parts by their first timestamp. The earliest 60% are for training, the next 20% for validation and the last 20% for testing.

This ordering showed that the failure rate is not stable. Across 20 equal-size time periods it ranges from 0.23% to 1.04%, with no clear trend. It is 0.308% in the validation period and 0.407% in the test period. Because PR-AUC depends on the failure rate, scores from the two periods can't be compared directly, and a threshold tuned on one period may not suit the next.

The models trained on the 10% sample from part 1, limited to the training period (75,325 parts, 5,185 failures). All scores come from the full validation and test periods.

## Three baselines

The baselines go from no information to all of it:

- **Majority** predicts "pass" for every part.
- **Logistic regression** sees only how many measurements each part has at each station. These station counts describe the part's route, not its measured values.
- **XGBoost**, with default settings, sees all 968 numeric measurements.

Results on the test period (236,616 parts, failure rate 0.407%):

| Model | PR-AUC | MCC | Recall at 1% alerts | Cost vs flagging nothing |
|---|---|---|---|---|
| Majority | 0.0041 | 0 | n/a | 100% |
| Logistic regression on station counts | 0.0166 | 0.079 | 11.6% | 90.9% |
| XGBoost on 968 measurements | 0.0120 | 0.063 | 10.1% | 94.5% |

The cost assumes 10 per false alarm and 500 per missed failure. Bosch publishes no costs, so I borrowed these from the [Scania truck challenge](https://people.dsv.su.se/~isak-kar/IDA2016Challenge.txt). A different ratio could change which model looks cheapest.

The logistic model's PR-AUC is about 4 times what guessing would score, which is still low. It also looks better than XGBoost, but I can't claim that. The two models use different features, each ran once, and with only 964 failures in the test period a gap of 0.0046 may be noise.

## A trap in the metrics

A model that gives every part the same score has learned nothing, yet mine first showed a recall of 1.45% at 1% alerts. When all scores are tied, the "riskiest 1%" is just whichever rows come first in the file. The report now shows `n/a` for any model that doesn't rank the parts.

## Next

Part 3 adds features for each station and for timing, and finds out what the models are really using.

**Details on GitHub:** [baseline results](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/baselines.md), [failure-rate experiment](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/prevalence_experiment.md).
