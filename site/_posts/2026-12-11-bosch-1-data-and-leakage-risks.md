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

This series is about predicting which parts fail the final quality check on a Bosch production line, using the public Kaggle data. This first part has no model in it. It covers the data, and the ways I could fool myself later.

## The problem

The training set has 1,183,747 parts. 6,879 of them failed the final quality check, which is **0.581%**. A model that predicts "pass" for everything is right about **99.4%** of the time and catches no failures. So accuracy is off the table as a headline metric. I report PR-AUC, MCC and recall at a fixed alert rate, always with the failure rate (the prevalence) beside them.

![Failure rate is 0.581% in the full training set and 5.54% in the working sample]({{ '/images/bosch/week1_failure_rate.png' | relative_url }})

The gray bar is my sample for fast iteration: every failure plus 10% of the passes. It is useful for training quickly, but its failure rate is almost ten times higher, so any score computed on it is not valid.

## The data

Only **18.9%** of the numeric cells have a value. A part visits some of the 52 stations, and the other cells stay empty, so the pattern of empty cells describes the route a part took. The features are anonymized (names like `L3_S36_F3939`: line 3, station 36, feature 3939), so I make no claims about physical causes.

![Share of cells filled: a public write-up's figures against the measured ones]({{ '/images/bosch/week1_fill_rate.png' | relative_url }})

Two outside sources had wrong numbers: the fill rates in a public write-up (the "NYC blog" in the chart) and the row count in a paper. I checked both against the files, and I use only numbers I can reproduce.

The CSVs are 2 to 3 GB each, so I converted them to Parquet once with DuckDB. The numeric file went from 2.1 GB to 219 MB.

## Ten ways to fool myself

Before modeling, I listed 10 leakage risks, each with a guard. Three matter most here:

- **Sampling before the split.** Scores on the working sample mean nothing (see the first chart), so every reported score comes from the full holdout.
- **Mixing time across the split.** Parts made close together share conditions, so a random split lets the model learn the time period instead of a failure pattern. The split has to follow time.
- **Trusting `Id` order.** `Id` looks like a production order, so I tested it. It isn't one (Spearman correlation of 0.002 with the first timestamp). Splitting by `Id` would be a random split in disguise.

## Next

Part 2 builds the time-ordered split and the first baselines, and shows how the usual metric can hide a weak model.
