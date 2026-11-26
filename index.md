---
layout: default
---

# Predicting League of Legends Wins at 15 Minutes

**By Adi Majumdar**

*DSC 80 Final Project — analysis of professional League of Legends match data from Oracle's Elixir, 2017–2026.*

---

## Introduction

This project looks at 86,006 complete professional League of Legends games played from 2017 to 2026. The main question is: **how well can we predict which team wins using only what has happened by the 15-minute mark?**

*(Full introduction coming soon.)*

---

## Data Cleaning and Exploratory Data Analysis

*(Coming soon.)*

---

## Assessment of Missingness

*(Coming soon.)*

---

## Hypothesis Testing

### Test 1: Blue-side advantage

- **Null hypothesis:** The blue side wins 50% of games.
- **Alternative hypothesis:** The blue side wins more than 50% of games.
- **Test statistic:** The blue side's win proportion, compared against 100,000 simulated Binomial(n, 0.5) draws. Significance level α = 0.05.

Blue won **53.15%** of the 86,006 games. None of the simulated win rates was that high (p ≈ 0), so we reject the null hypothesis. The data are consistent with the blue side having a real advantage, possibly from first pick in the draft or the map layout.

### Test 2: Game length, LCK vs. LPL

- **Null hypothesis:** LCK and LPL games come from the same distribution of game length.
- **Alternative hypothesis:** They come from different distributions.
- **Test statistic:** Difference in mean game length (LCK − LPL), using a permutation test with 5,000 shuffles. Significance level α = 0.05.

LCK games averaged **1.24 minutes longer** than LPL games (33.6 vs. 32.3 minutes). The largest permuted difference was only about 0.57 minutes (p ≈ 0), so we reject the null hypothesis. This is consistent with the LCK's reputation for a slower, more controlled style.

---

## Framing a Prediction Problem

The task is **binary classification**: predict whether a team wins a game using only stats available at 15 minutes, so no information from later in the game leaks into the prediction. The two classes are exactly balanced, so **accuracy** is the evaluation metric.

---

## Baseline Model

The baseline is an sklearn `Pipeline` with logistic regression and two features:

| Feature | Type | Encoding |
|---|---|---|
| `golddiffat15` | Quantitative | Standardized |
| `side` | Nominal | One-hot (one category dropped) |

The data were split by game, 75% train and 25% test, so both teams from the same game land on the same side of the split.

| | Accuracy |
|---|---|
| Train | 74.1% |
| Test | 74.4% |

That is well above the 50% you would get by guessing. Train and test accuracy are almost the same, so the model is underfitting rather than overfitting.

---

## Final Model

*(Coming soon.)*

---

## Fairness Analysis

*(Coming soon.)*
