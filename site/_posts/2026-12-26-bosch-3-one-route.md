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

The baselines in part 2 were weak, so the next step was to give the models better features. The new features didn't help. Finding out why led to something more useful than a higher score: one route through the line where 18% of the parts fail.

## Two feature families, no gain

I added two families of features, both built without looking at which parts failed. The columns behind them were chosen on the training period only, which kept 702 of the 968 numeric columns: those at least 1% filled and not constant.

- **Station summaries:** the mean, minimum and maximum of a part's measurements at each station. My first version mixed columns with different units, so the maximum was dominated by the columns with the largest scale. I fixed that by rescaling each column with its training mean and standard deviation.
- **Timing:** how long a part spent on the line, when it reached each station and how long it stayed there. All times count from the part's own start. A model that relies on calendar time can't carry over to the test period, because that period lies in the future.

The table shows PR-AUC on the test period (236,616 parts, failure rate 0.407%). Guessing would score about 0.004.

| Features | Logistic regression | XGBoost |
|---|---|---|
| Station counts (part 2) | 0.0166 | not run |
| All 968 measurements (part 2) | not run | 0.0120 |
| Counts + summaries, original units | 0.0087 | 0.0150 |
| Counts + summaries, rescaled | 0.0092 | 0.0135 |
| Counts + timing | 0.0162 | 0.0161 |

No combination beat the plain station counts. I can't rank the combinations against each other either, because the scores are unstable with so few failures (728 in validation, 964 in test). XGBoost with rescaled summaries, for example, scored 0.0135 on test but only 0.0052 on validation, where guessing scores 0.0031.

## One route

To see what the models were using, I looked at XGBoost's gain, which measures how much each feature improved the model. In the version with timing features, two features did most of the work: a timing feature at station `L3_S32`, with 8% of the gain, and the count of measurements at station `L3_S33`, with 60%.

That pointed to the path parts take through these two stations, so I compared the failure rate of every combination, using the training period only.

![Failure rate by route: parts that visit L3_S32 and skip L3_S33 fail at 17.99%, every other route at about 0.6%]({{ '/images/bosch/week3_route_failure_rate.png' | relative_url }})

Parts that visit `L3_S32` but have no measurement at `L3_S33` fail at **18.0%**. Every other combination fails at about 0.6%.

The rule also held on the validation period, which had played no part in finding it. There, 13.2% of the parts on this route failed (140 of 1,064), against 0.25% of all others. The drop from 18% to 13% is a mild sign that the pattern changes over time.

## Why this is not a success story yet

- **The route covers a minority.** It holds only 14.8% of the failures in training and 19.2% in validation. About 80% of failures happen somewhere else.
- **Elsewhere, counts and timing don't help.** Outside the route, the models built on counts and timing score about the same as guessing. The model on all 968 measurements does better there, at about 3 times guessing, so the measurements hold a weak signal that my summaries lost.
- **The route may be a symptom.** Parts might be sent to `L3_S32` because something already went wrong. The route would then follow a failure instead of warning about it, and it would only help if the prediction is made after that station. The anonymized data can't settle this.

## A note on random seeds

I ran each XGBoost model with three random seeds to see how much its scores vary, and got the same score three times. With default settings, XGBoost uses every row and column, so the seed has nothing to change. Repeating a run only tells you something once random sampling is switched on.

## Next

Part 4 looks at class imbalance: how many passing parts to train on, how to weight the failures, and how to turn scores into probabilities that can be trusted.

**Details on GitHub:** [station summaries](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/week3_station_features.md), [timing features](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/week3_date_features.md), [route analysis](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/route_analysis.md), [validation check of the route](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/route_flag_check.md).
