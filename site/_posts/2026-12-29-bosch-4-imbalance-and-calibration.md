---
title: "Bosch failure prediction: handling class imbalance and calibrating probabilities [4/9]"
short_title: "Handling class imbalance and calibrating probabilities"
series: bosch
part: 4
date: 2026-12-29
permalink: /posts/2026/12/bosch-imbalance-and-calibration/
excerpt: "Training on fewer passing parts gave a better ranking but probabilities about 60 times too high. One line of arithmetic fixed most of that."
tags:
  - machine-learning
  - manufacturing
  - bosch-production-line
---

Only 0.7% of the parts in the training period fail. That forces two decisions: how to train on such rare failures, and how to turn the model's scores into probabilities an inspector could act on.

The model here is XGBoost with default settings. It uses the route from part 3, the station counts and 702 measurement columns.

## How many passing parts to keep

There are two common ways to give rare failures more influence: train on fewer passing parts, or give each failure a larger weight. I compared both on the full validation period (236,643 parts, 728 failures). "Full weight" in the chart means that the failures together count as much as all the passing parts.

![Validation PR-AUC falls as more passing parts are kept: from 0.042 at 3% to 0.010 at 100% without weights, and from 0.041 at 10% to 0.027 at 100% with full weights]({{ '/images/bosch/bosch4_passes_kept.png' | relative_url }})

Weighting the failures raised PR-AUC wherever I tried it. Keeping more passing parts lowered it, even with weights. I therefore kept 10% of the passing parts and gave each failure the full weight of 13.5. Some settings scored slightly higher or lower, but differences of a few thousandths are noise here.

**This result did not generalize.** It is suspicious when more data makes a model worse, so I came back to the question later in the project. With smaller trees that learn more slowly, keeping all the passing parts scored about the same as the 10% sample when both used weights, and slightly higher when neither did. The effect came from XGBoost's default settings, not from the data.

I also tested SMOTE later, a popular method that creates synthetic failures. It scored below the simple 10% sample with weights.

## Scores are not probabilities

Sampling and weighting have a side effect: they make the model believe failures are far more common than they are. On validation data, its average predicted probability was 23.6%, while the actual failure rate was 0.37%. The scores were about 60 times too high.

Because I know exactly how I distorted the data, I can undo it:

> corrected odds = model odds × share of passing parts kept ÷ failure weight

Here that means multiplying the odds by 0.10 ÷ 13.5. A score of 0.73, for example, becomes a probability of about 2%.

I compared this formula with two standard methods that learn the correction from data, Platt scaling and isotonic regression. They learned it from the earlier half of the validation period, so I judged all three on the later half and on the test period. The chart shows the raw scores, the formula and Platt scaling.

![Reliability curves on validation and test: raw scores lie far to the right of the diagonal, while the corrected and Platt-scaled probabilities lie near it]({{ '/images/bosch/bosch4_reliability.png' | relative_url }})

Each point is a group of parts with similar scores, and a perfectly calibrated model lies on the diagonal. The raw scores are far off it. All three corrections performed about the same, so I kept the formula, because it has nothing to fit.

The corrected probabilities still run low on the test period. The formula predicts 0.27% on average, while 0.41% of the parts failed. As part 2 showed, the failure rate keeps changing over time, so probabilities that fit one period can be off in the next.

## Choosing when to raise an alert

With calibrated probabilities, the alert rule follows from the costs. If a false alarm costs 10 and a missed failure costs 500 (the Scania costs from part 2), flagging a part pays off when its failure probability is at least 10 ÷ 510, or 1.96%.

I compared this rule with two thresholds tuned on validation. Results on the test period (236,616 parts, failure rate 0.407%):

| Alert rule | Parts flagged | Failures caught | Flagged parts that fail | MCC | Cost vs flagging nothing |
|---|---|---|---|---|---|
| Best MCC on validation | 0.34% | 7.5% | 8.9% | 0.078 | 94.1% |
| Lowest cost on validation | 0.45% | 8.8% | 8.0% | 0.080 | 93.2% |
| Probability of at least 1.96% | 0.41% | 8.8% | 8.8% | 0.084 | 93.0% |

The rule from the costs did as well as the two tuned ones, without any tuning.

## What calibration does not fix

- **The model still separates parts poorly.** Only the top 0.5% of parts clearly fail more often than the rest: 13% of them in validation and 7.6% in test. The Brier score, which measures the average squared error of the probabilities, is barely better than predicting the same average rate for every part.
- **The savings shrink over time.** Each rule cut the cost by about 15% on validation, but only by 6% to 7% on test.

Calibration makes the numbers honest. It doesn't make them more informative.

## Next

Part 5 tests seven feature families one by one, to see which of them earn their place in the model.

**Details on GitHub:** [imbalance comparison](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/imbalance_comparison.md), [calibration and thresholds](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/calibration_thresholds.md), [later sampling tests, including SMOTE](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/sampling_methods.md).
