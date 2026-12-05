---
layout: default
---

# Predicting League of Legends Wins at 15 Minutes

**By Adi Majumdar**

*DSC 80 Final Project — analysis of professional League of Legends match data from Oracle's Elixir, 2017–2026.*

---

## Introduction

League of Legends is one of the biggest esports in the world: two teams of five fight to destroy each other's base, earning gold and experience along the way to buy items and level up. [Oracle's Elixir](https://oracleselixir.com/) publishes detailed statistics for professional games from leagues around the world, including snapshots of each game at the 15-minute mark.

This project centers on one question: **how well can we predict which team wins a professional game using only what has happened by the 15-minute mark, and which early advantages matter most?**

A pro game lasts about 32 minutes on average, so 15 minutes is roughly halfway. If the state of the game at 15 minutes predicts the winner well, early leads "snowball"; if not, comebacks are common. That matters to fans watching a game live, to coaches deciding how much to invest in the early game, and to anyone curious how decisive early leads are in competitive games.

**What I found, in short:** the state of the game at 15 minutes picks the winner about **75%** of the time. Gold lead alone gets most of the way there (74.4% test accuracy). Adding experience, creep-score and kill leads plus early objectives raises it to 75.3%. Along the way, the blue side wins 53.2% of games, LCK games run about 1.2 minutes longer than LPL games, and the final model is somewhat less accurate for LPL games (74.3%) than for LCK games (77.4%).

The raw data cover 2017–2026 and contain **1,154,592 rows**: 12 per game, one for each of the 10 players and one for each of the 2 teams. After cleaning, the analysis uses **172,012 team rows from 86,006 games**. The relevant columns are:

| Column | Description |
|---|---|
| `gameid` | Unique identifier of a game |
| `league` | League or tournament the game was played in (e.g. LCK, LPL, LEC) |
| `year` | Year the game was played |
| `side` | Map side of the team: `Blue` or `Red` |
| `result` | 1 if the team won, 0 if it lost |
| `gamelength` | Length of the game, in seconds |
| `golddiffat15` | Team's gold minus the opponent's gold at 15 minutes |
| `xpdiffat15` | Team's experience minus the opponent's at 15 minutes |
| `csdiffat15` | Team's creep score (minions and monsters killed) minus the opponent's at 15 minutes |
| `killsat15`, `deathsat15` | Team's kills and deaths by 15 minutes |
| `firstblood`, `firstdragon`, `firstherald`, `firsttower` | 1 if the team got that objective first, else 0 |
| `datacompleteness` | `complete` or `partial`: whether detailed in-game data were recorded |

---

## Data Cleaning and Exploratory Data Analysis

### Data cleaning

1. **Kept only team rows.** Each game has 10 player rows and 2 team rows. Since the question is about which team wins, I kept the team rows, giving two rows per game, one per team.
2. **Kept only `complete` rows.** Some leagues, mainly China's LPL and LDL, are recorded as `partial` because their detailed game timelines weren't available. Almost all of their 15-minute stats are missing (see Assessment of Missingness), so they can't help answer the question.
3. **Dropped 38 team rows with no 15-minute snapshot.** These are `complete` rows that are still missing every 15-minute stat, and the whole question depends on those values.
4. **Converted `gamelength` from seconds to minutes** (`gamelength_min`) so it's easier to read.

The `first...` objective columns are still missing in 40–128 rows. I left them as missing and treat them as "did not get the objective" in the model. I also checked that the cleaned data are consistent: every game has exactly two team rows and exactly one winner, and the two teams' gold differences cancel out. Here are the first few rows of the cleaned data (selected columns):

| gameid          | league   |   year | side   |   result |   gamelength_min |   golddiffat15 |   xpdiffat15 |   killsat15 |   deathsat15 |   firstblood |   firsttower |
|:----------------|:---------|-------:|:-------|---------:|-----------------:|---------------:|-------------:|------------:|-------------:|-------------:|-------------:|
| TREU/1001490056 | EU CS    |   2017 | Blue   |        1 |            33.72 |           2864 |         2168 |           3 |            0 |            1 |            1 |
| TREU/1001490056 | EU CS    |   2017 | Red    |        0 |            33.72 |          -2864 |        -2168 |           0 |            3 |            0 |            0 |
| TREU/1001490066 | EU CS    |   2017 | Blue   |        0 |            29.7  |          -4520 |        -4241 |           0 |            7 |            0 |            0 |
| TREU/1001490066 | EU CS    |   2017 | Red    |        1 |            29.7  |           4520 |         4241 |           7 |            0 |            1 |            1 |
| TREU/1001490072 | EU CS    |   2017 | Blue   |        0 |            41.08 |            984 |         1094 |           2 |            0 |            1 |            1 |

### Univariate analysis

These plots use one row per game, the blue side's row, so each game counts once.

<iframe
  src="assets/uni-golddiff.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

The blue side's gold lead at 15 minutes is roughly bell-shaped and centered just above zero (median +264 gold), with a standard deviation of about 3,000. Only 28.4% of games are within 1,000 gold at 15 minutes, and 9.5% already have a lead of 5,000 or more, so most games are already lopsided at the halfway point.

<iframe
  src="assets/uni-gamelength.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

Games average 32.0 minutes (median 31.2), with a long right tail of slow games lasting up to 95 minutes. Only 9.6% end before 25 minutes, so the 15-minute mark is genuinely early in almost every game.

### Bivariate analysis

<iframe
  src="assets/bi-golddiff-winrate.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

Win rate climbs smoothly with a team's gold lead at 15 minutes: teams about 2,750 gold behind win 18.0% of the time, while teams about 2,750 ahead win 82.0%. This S-shaped relationship is what a logistic regression models, which is why I chose it for the baseline.

<iframe
  src="assets/bi-objectives-winrate.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

Teams that took none of the four early objectives (first blood, dragon, herald and tower) won only 17.0% of their games, while teams that took all four won 83.2%. Early objectives carry information beyond gold, which motivated the `early_objectives` feature in the final model.

### Interesting aggregates

Win rate by the size of a team's 15-minute gold lead, split by map side:

| Gold lead at 15 min |   Blue win rate |   Red win rate |   Share of team rows |
|:----------------|----------------:|---------------:|---------------------:|
| Behind by 3k+   |           0.083 |          0.076 |                0.145 |
| Behind by 1k–3k |           0.272 |          0.251 |                0.212 |
| Within 1k       |           0.505 |          0.495 |                0.284 |
| Ahead by 1k–3k  |           0.749 |          0.728 |                0.212 |
| Ahead by 3k+    |           0.924 |          0.917 |                0.145 |

A 3,000+ gold lead at 15 minutes turns into a win more than 91% of the time on either side, while games within 1,000 gold are essentially coin flips. At every lead size, blue wins slightly more often than red, a first hint of the blue-side advantage tested below.

Grouping by year shows how the game has changed (one row per game):

| Year | Games | Blue win rate | Avg. length (min) | Avg. size of gold lead at 15 |
|---:|---:|---:|---:|---:|
| 2017 | 4,221 | 0.551 | 35.5 | 2,139 |
| 2018 | 5,490 | 0.538 | 34.1 | 2,078 |
| 2019 | 7,671 | 0.529 | 32.3 | 2,466 |
| 2020 | 9,681 | 0.527 | 32.2 | 2,395 |
| 2021 | 10,886 | 0.529 | 31.4 | 2,460 |
| 2022 | 10,550 | 0.523 | 31.7 | 2,481 |
| 2023 | 9,333 | 0.533 | 31.4 | 2,359 |
| 2024 | 8,824 | 0.530 | 31.4 | 2,332 |
| 2025 | 9,339 | 0.532 | 32.0 | 1,974 |
| 2026 | 9,824 | 0.537 | 31.4 | 2,411 |

Blue's win rate has stayed between 52% and 55% every year, so the blue-side advantage isn't limited to one era. Average game length fell from 35.5 minutes in 2017 to about 31.4 minutes recently, so 15 minutes now covers a larger share of a typical game. *(The 2026 file also contains 187 games labeled 2027, left out of this table.)*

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
