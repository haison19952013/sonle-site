---
title: "Bosch failure prediction: tracing the signal to one production route [3/9]"
short_title: "Tracing the signal to one production route"
series: bosch
part: 3
date: 2026-12-26
permalink: /posts/2026/12/bosch-one-route/
redirect_from:
  - /posts/2026/12/bosch-week-3/
excerpt: "Two feature families added nothing. Looking into why led to a single route through the line where 18% of parts fail."
tags:
  - machine-learning
  - manufacturing
  - bosch-production-line
---

New features were supposed to make the models better. They didn't. What I found instead was more useful than a higher score.

## Two feature families, no gain

I added two families to the baselines from part 2, both built without labels. The columns they use were chosen on the training split only: 702 of 968 numeric columns (at least 1% filled, not constant).

- **Per-station summaries:** mean, min and max of the measurements at each station. The first version mixed columns with different units, so a station's max was dominated by its largest-scale column. I fixed that by z-scoring each column with the training mean and standard deviation.
- **Timing:** how long a part spent on the line, plus the offset and dwell time at each station. I left out absolute time, because the test split lies in the future and a model keyed on a date can't carry over.

Test PR-AUC, on the same 236,616 unsampled parts (prevalence 0.407%, so a random scorer gets about 0.004):

| Features | Logistic | XGBoost |
|---|---|---|
| Station counts (part 2) | 0.0166 | not run |
| All 968 raw columns (part 2) | not run | 0.0120 |
| Counts + raw summaries | 0.0087 | 0.0150 |
| Counts + z-scored summaries | 0.0092 | 0.0135 |
| Counts + timing | 0.0162 | 0.0161 |

None of them beat the plain station counts. I also can't rank them against each other. With 728 validation and 964 test failures, the scores are unstable: XGBoost with z-scored summaries scored 0.0052 on validation, near no signal, and 0.0135 on test.

## One route

In XGBoost with timing features, the count of measurements at station `L3_S33` carried 60% of the gain, and nothing else passed 2% except one timing feature at `L3_S32`. So I looked at routes, using the training split only.

![Failure rate by route: parts that visit L3_S32 and skip L3_S33 fail at 17.99%, every other route at about 0.6%]({{ '/images/bosch/week3_route_failure_rate.png' | relative_url }})

Parts that visit `L3_S32` but have no measurement at `L3_S33` fail at **18.0%**. Every other combination is at about 0.6%.

I then checked the rule on the validation split, which had played no part in finding it: 13.2% (140 of 1,064 parts) against 0.25% for everything else. The rate fell from 18% to 13%, a mild sign of drift.

## Why this is not a success story yet

- **It covers a minority.** The route holds only 14.8% of training failures and 19.2% of validation failures. About 80% of failures are somewhere else.
- **Elsewhere, the count and timing models are close to random.** Outside the route their validation PR-AUC is 0.0027 to 0.0028, against a prevalence of 0.0025. The model on all 968 raw columns does better, at about 3 times random, so the raw measurements hold a weak signal that my summaries lost.
- **The route may be a symptom.** If parts are sent to `L3_S32` after an earlier problem, the route follows the failure process instead of warning about it. It is only usable if the prediction is made after that step. I can't tell which it is, because the features are anonymized.

## A note on seeds

XGBoost with default settings doesn't sample rows or columns, so three seeds gave identical scores. Repeating a run over seeds only says something once subsampling is switched on.

## Next

Part 4 looks at class imbalance: how many passing parts to train on, how to weight the failures, and how to turn the scores into probabilities that can be trusted.
