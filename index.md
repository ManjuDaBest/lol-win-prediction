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

### NMAR analysis

I don't believe `golddiffat15` (a team's gold lead at 15 minutes) is **NMAR** (not missing at random). Its value doesn't control whether it gets recorded: a team with a big lead is no more or less likely to be missing it than a team that is behind. Instead, the 15-minute stats are missing because Oracle's Elixir couldn't get detailed game timelines for some leagues, mainly China's LPL and LDL, whose games are marked `partial`. If we knew which data feed each league uses and whether that feed provides timelines, the missingness would be fully explained by observed information, making it MAR (missing at random).

### Missingness dependency

About **10.1%** of the 96,216 games (one row per game, including `partial` rows) are missing `golddiffat15`. I ran two permutation tests on the missingness of this column, each with 500 shuffles and α = 0.05.

**Does missingness depend on `league`?** Using total variation distance (TVD) as the test statistic, the observed TVD was **0.917**, while the largest simulated TVD was only 0.048 (p-value ≈ 0). We reject the null hypothesis: the missingness of `golddiffat15` **depends on league**. Almost all games with missing values come from a handful of leagues.

<iframe
  src="assets/missingness-league.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

**Does missingness depend on `gamelength`?** Using the Kolmogorov–Smirnov (KS) statistic, the observed value was **0.011** (p-value = 0.20). We fail to reject the null hypothesis: there is no evidence that missingness **depends on game length**. Games average 32.0 minutes whether or not the 15-minute stats are missing, and the two distributions overlap almost completely.

<iframe
  src="assets/missingness-gamelength.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

Because missingness depends on league but not on how the game went, dropping these rows mostly removes certain leagues rather than certain kinds of games. My models therefore use only the `complete` rows, and their results apply mainly to leagues with full data.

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

### Features added

On top of `golddiffat15` and `side`, the final model uses more information available at 15 minutes, including two engineered features:

| Feature | Type | Why it should help |
|---|---|---|
| `xpdiffat15` | Quantitative | Experience lead. Gold can come from one lucky fight; levels show a steadier advantage across the team. |
| `csdiffat15` | Quantitative | Creep-score lead. Farm advantages turn into items and gold later in the game. |
| `killdiffat15` = kills − deaths at 15 | Quantitative (engineered) | Shows who is winning team fights, which lets a team force objectives later. |
| `early_objectives` = first blood + first dragon + first herald + first tower | Ordinal count, 0–4 (engineered) | Measures early map control. Early objectives give lasting buffs and gold that snowball. |

Quantitative features are standardized and `side` is one-hot encoded. All steps, including feature engineering, run inside a single sklearn `Pipeline`.

### Model selection

I compared two algorithms, tuning each with `GridSearchCV` (3-fold, grouped by game so both teams of a game stay in the same fold) on the training set only:

- **Logistic regression**, tuning the regularization strength `C` ∈ {0.01, 0.1, 1, 10}. Best: `C = 1`, CV accuracy 75.24%.
- **Random forest**, tuning `max_depth` ∈ {8, 12, 16} (how complex each tree can be) and `min_samples_leaf` ∈ {50, 200} (how much each leaf is smoothed). Best: `max_depth = 12`, `min_samples_leaf = 200`, CV accuracy 75.16%.

The **final model is logistic regression with `C = 1`**, because it had the higher cross-validated accuracy and is simpler to interpret.

### Performance

Both models were evaluated on the same held-out test set as the baseline:

| Model | Train accuracy | Test accuracy |
|---|---|---|
| Baseline (logistic regression, 2 features) | 74.11% | 74.43% |
| **Final (logistic regression, new features)** | **75.24%** | **75.31%** |
| Random forest, new features | 75.48% | 75.33% |

The final model improves test accuracy by about 0.9 percentage points over the baseline, without overfitting (train and test accuracy are nearly equal). The random forest did no better, which suggests the 15-minute advantages combine roughly additively.

<iframe
  src="assets/final-confusion-matrix.html"
  width="100%"
  height="440"
  frameborder="0"
></iframe>

---

## Fairness Analysis

**Does the final model perform worse for LPL games than for LCK games?**

- **Group X:** test-set games from the LPL (China). **Group Y:** test-set games from the LCK (Korea).
- **Evaluation metric:** accuracy, since every game has exactly one winner and one loser.
- **Null hypothesis:** The model is fair. Its accuracy for LPL and LCK games is roughly the same, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its accuracy for LPL games is lower than for LCK games.
- **Test statistic:** accuracy(LPL) − accuracy(LCK), using a permutation test with 10,000 shuffles of the league labels. Significance level α = 0.05.

I chose this direction because LPL games are shorter (see Hypothesis Testing), which fits a faster, more volatile style where a 15-minute lead is less reliable.

The model was **77.4%** accurate for LCK games and **74.3%** for LPL games, a difference of −3.1 percentage points. Only about 1.3% of shuffles produced a difference this low (**p-value ≈ 0.013**), so we reject the null hypothesis. The evidence suggests the model is less accurate for LPL games. This doesn't prove the model is unfair, since other differences between the two leagues could also explain the gap.

<iframe
  src="assets/fairness-null.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>
