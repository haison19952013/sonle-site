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

Only 0.7% of the training parts fail. This part covers two decisions that follow from that: how to train on such rare failures, and how to turn the model's scores into probabilities an inspector could act on.

The model is XGBoost with default settings on the route flag from part 3, the station counts and 702 raw measurement columns.

## How many passing parts to keep

There are two common ways to give rare failures more influence: train on fewer passing parts, or give each failure a larger weight. I compared them on the same 236,643 validation parts (728 failures, prevalence 0.308%).

![Validation PR-AUC falls as more passing parts are kept: from 0.042 at 3% to 0.010 at 100% without weights, and from 0.041 at 10% to 0.027 at 100% with full weights]({{ '/images/bosch/bosch4_passes_kept.png' | relative_url }})

"Full weight" means the failures together count as much as the passes. Weighting helped wherever I tried it, and keeping more passing parts lowered the score even with weights. I kept every failure plus 10% of the passes, with the full weight of 13.5. It scored about as well as anything else in the comparison (steps of a few thousandths are noise here) and trained in 4 seconds instead of 18.

**This result did not generalize.** More data making a model worse is suspicious, so I came back to it later in the project. With smaller, slower-learning trees, keeping all the passing parts scored about the same as the 10% sample when both used weights, and slightly higher when neither did. The effect came from the default settings, not from the data.

I also tested SMOTE later, which creates synthetic failures. It scored below the simple 10% sample with weights.

## Scores are not probabilities

Sampling and weighting have a side effect: the model believes failures are far more common than they are. On the later half of the validation period it predicted an average failure probability of 23.6%. The actual rate was 0.37%, so the scores were about 60 times too high.

Because I know exactly how I distorted the data, I can undo it:

> corrected odds = model odds × share of passes kept ÷ failure weight

Here that means multiplying the odds by 0.10 ÷ 13.5. A raw score of 0.73 becomes a probability of about 2%.

![Reliability curves on validation and test: raw scores lie far to the right of the diagonal, while the corrected and Platt-scaled probabilities lie near it]({{ '/images/bosch/bosch4_reliability.png' | relative_url }})

Each point is a group of parts with similar scores, and points on the diagonal are perfectly calibrated. The formula brings the average prediction to 0.32% on validation and 0.27% on test, where the actual rate is 0.41%.

I compared it with two standard methods that learn the correction from data, Platt scaling and isotonic regression. All three performed about the same, so I kept the formula, because there is nothing to fit. All three also predict too low on test, where failures were more common than in the period before.

## Choosing when to raise an alert

With calibrated probabilities, the alert rule follows from the costs. If a false alarm costs 10 and a missed failure costs 500, flagging a part pays off when its failure probability is at least 10 ÷ 510, or 1.96%. These costs are borrowed from the Scania truck challenge, because Bosch publishes none.

I compared that rule with two thresholds tuned on validation. Test results, 236,616 parts, prevalence 0.407%:

| Alert rule | Parts flagged | Failures caught | Precision | MCC | Cost vs flagging nothing |
|---|---|---|---|---|---|
| Best MCC on validation | 0.34% | 7.5% | 8.9% | 0.078 | 94.1% |
| Lowest cost on validation | 0.45% | 8.8% | 8.0% | 0.080 | 93.2% |
| Probability of at least 1.96% | 0.41% | 8.8% | 8.8% | 0.084 | 93.0% |

The rule with no tuning did as well as the tuned ones.

## What calibration does not fix

- **The model still separates poorly.** Only the top 0.5% of parts clearly fail more often than the rest (13% on validation, 7.6% on test). Measured by Brier score, the corrected probabilities are barely better than predicting the average rate for every part.
- **The savings shrink over time.** Each rule cut the cost by about 15% on validation but only 6% to 7% on test.

Calibration makes the numbers honest. It doesn't make them more informative.

## Next

Part 5 tests seven feature families one by one, to see which of them earn their place in the model.
