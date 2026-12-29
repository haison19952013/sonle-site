---
title: "Bosch failure prediction: auditing the data before modeling [1/9]"
short_title: "Auditing the data before modeling"
series: bosch
part: 1
date: 2026-12-11
permalink: /posts/2026/12/bosch-data-and-leakage-risks/
redirect_from:
  - /posts/2026/12/bosch-week-1/
excerpt: "Before training any model: how rare the failures are, why most of the data is empty, and ten ways the validation could mislead me."
tags:
  - machine-learning
  - manufacturing
  - bosch-production-line
---

This series is about predicting which parts fail the final quality check on a Bosch production line, using the public data from a [Kaggle competition](https://www.kaggle.com/c/bosch-production-line-performance). This first article has no model in it. It audits the data and lists the ways a validation score could mislead me.

## The problem

The training set has 1,183,747 parts, of which 6,879 failed the final quality check. That is a failure rate of **0.581%**. A model that predicts "pass" for every part would therefore be right about **99.4%** of the time and catch no failures, which rules out accuracy as a headline metric. Part 2 explains the metrics I use instead.

The low failure rate also affects how I work. To train quickly, I built a smaller sample that keeps every failure but only 10% of the passing parts. In that sample the failure rate is almost ten times too high, so any score computed on it is not valid.

![Failure rate is 0.581% in the full training set and 5.54% in the working sample]({{ '/images/bosch/week1_failure_rate.png' | relative_url }})

## The data

Each part visits only some of the 52 stations on the line, and the cells for all other stations stay empty. As a result, only **18.9%** of the numeric cells hold a value. The empty cells still carry information, because their pattern describes the route a part took.

The measurements themselves are anonymized. A name like `L3_S36_F3939` says only line 3, station 36, feature 3939, so I make no claims about physical causes.

Before using numbers from other people's work on this data, I checked them against the files. Some were wrong, including the row count in a [paper](https://arxiv.org/html/1701.00705), and the share of filled cells in a [blog post from the NYC Data Science Academy](https://nycdatascience.com/blog/student-works/15212/).

![Share of cells filled: the NYC blog post's figures against the measured ones]({{ '/images/bosch/week1_fill_rate.png' | relative_url }})

The files are also large, at 2 to 3 GB each as CSV. I converted them once to Parquet, a compressed column format, with DuckDB. That took the numeric file from 2.1 GB to 219 MB.

## Ten ways to fool myself

Leakage means that information the model would not have in real use reaches training or evaluation. Scores then look good until the model is deployed. Before modeling, I listed 10 such risks, each with a guard. Three matter most here:

- **Sampling before the split.** A test set drawn from the small sample would have the wrong failure rate, so every reported score comes from the full data.
- **Mixing time across the split.** Parts made close together share conditions. If the split is random, the model can recognize the time period instead of a failure pattern, so the split has to follow time.
- **Trusting `Id` order.** `Id` looks like a production order, which would make it a convenient way to split by time. I tested that, and it isn't one: its correlation with each part's first timestamp is 0.002. Splitting by `Id` would be a random split in disguise.

## Next

Part 2 builds the time-ordered split and the first baselines, and shows how a popular metric can hide a weak model.

**Details on GitHub:** [data profile](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/data/profile_numeric.md), [all ten leakage risks](https://github.com/haison19952013/bosch-production-line-performance/blob/main/docs/data/leakage_risks.md).
