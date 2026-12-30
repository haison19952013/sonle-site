---
title: "Bosch failure prediction: testing which features earn their place [5/9]"
short_title: "Testing which features earn their place"
series: bosch
part: 5
date: 2026-12-30
permalink: /posts/2026/12/bosch-feature-families/
excerpt: "I tested seven feature families and found no clear gain beyond the route. Later, with better model settings, one of the rejected families came back."
tags:
  - machine-learning
  - manufacturing
  - bosch-production-line
---

By this point I had seven families of features, 1,567 columns in total. More columns cost more to maintain, so each family should prove that it improves the model. In this test none of them did, beyond the route signal from part 3. A later retest changed that answer for one family.

## The seven families

Each family describes a part in a different way. I first trained XGBoost on each family alone and scored it on the validation period (236,643 parts, failure rate 0.308%), where guessing would score a PR-AUC of about 0.003.

| Family | What it describes | Columns | Recall at 1% alerts | PR-AUC |
|---|---|---|---|---|
| Station counts | Number of measurements at each station | 51 | 19.9% | 0.048 |
| Missing flags | Whether each measurement is missing | 702 | 20.0% | 0.046 |
| Measurements | The measured values | 702 | 19.9% | 0.037 |
| Timing | Total time, arrival and stay at each station | 105 | 19.7% | 0.036 |
| Time per line | Time on each line, number of stations visited | 5 | 16.3% | 0.028 |
| Route flag | Visits `L3_S32` but has no measurement at `L3_S33` | 1 | 19.8% | 0.028 |
| Path code | The exact set of stations visited, as one category | 1 | 6.0% | 0.014 |

The route flag is a single yes/no column, yet inspecting the riskiest 1% of parts by that flag alone catches 19.8% of the failures. All seven families together catch 20.6%. The families probably find mostly the same parts at this alert rate, because the route from part 3 holds 19.2% of the validation failures.

## Two ways to test a family

A family's score on its own doesn't show whether the model needs it, because the families overlap. The station counts, for example, already contain the information in the route flag. So I asked two questions:

- **Removal:** does the full set get worse without this family?
- **Addition:** does a small base, the route flag plus the station counts, get better with it?

Small differences can come from chance, and I controlled for two sources of it. To reduce the effect of the random seed, I trained each model with three seeds and averaged their scores. To measure the effect of having only 728 failures, I resampled the validation parts 200 times and computed a 95% interval for each difference. If the interval contains zero, the test shows neither a gain nor a loss.

In the chart, a dot to the right of zero means that the model scored higher with the family than without it.

![Change in PR-AUC from each feature family with 95% intervals. In the full set every interval contains zero. Added to the route columns, only timing has an interval that excludes zero, and its effect is negative]({{ '/images/bosch/bosch5_feature_families.png' | relative_url }})

On the left, every interval contains zero: the full set can lose any single family without a measurable change. On the right, no family improved the base. The only interval that excludes zero belongs to timing, and it points the wrong way: adding timing lowered PR-AUC from 0.050 to 0.038.

I therefore kept the route flag and the station counts, and later dropped the other five families.

## The answer depended on the model settings

These tests used XGBoost's default tree settings, and part 4 has already shown how misleading those can be. After finding better settings (200 trees of depth 3 with a learning rate of 0.05), I retested the measurements and the timing features, this time together with the time per line.

The retest was also stricter. It scored the model on four consecutive time blocks instead of one period (567,917 parts, 3,500 failures, failure rate 0.616%). By then the base had also gained 13 categorical columns, and once the measurements were kept, they joined the base for the timing test. For the retest, I wrote the rule for keeping a family before running it: the interval must lie above zero, at least three of the four blocks must not get worse, and recall at 3% alerts must not fall.

| Family added | Tree settings | Change in PR-AUC | 95% interval | Decision |
|---|---|---|---|---|
| Measurements | Default | +0.0017 | −0.0048 to +0.0082 | Not kept |
| Measurements | Better | +0.0091 | +0.0033 to +0.0152 | **Kept** |
| Timing and time per line | Better | +0.0018 | +0.0004 to +0.0034 | Not kept |

The first row comes from an earlier run on the same four blocks. It used the same parts and the same columns as the second row, so the difference between them comes from the tree settings. With the better ones, the measurements raised PR-AUC from 0.079 to 0.088, and they are still in the final model.

Timing no longer hurt. Its small gain passed the first two conditions but not the third, because recall at 3% alerts fell slightly, so it stayed out.

## What I take from this

- **"No gain" is a statement about one model.** I had rejected the measurements because one configuration couldn't use them. The settings should come first, and the feature tests after them.
- **One clear result among many can be chance.** I computed 12 intervals in the first test, and the only one that excluded zero didn't hold up under the new setup. Different columns and time periods were involved, so I can't say which change removed the effect.
- **A rule written in advance prevents wishful choices.** Timing had a small gain and an interval above zero, which would be easy to accept after the fact.

## Next

Part 6 looks at leakage: how much a score rises when the data is split or prepared the wrong way.

**Details on GitHub:** [feature family test](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/feature_ablation.md), [measurements with default settings](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/categorical_folds.md), [measurements retest](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/raw_columns_retest.md), [timing retest](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/results/timing_retest.md).
