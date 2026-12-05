---
layout: default
---

# Halftime on the Rift: Predicting League of Legends Wins at 15 Minutes

**By Adi Majumdar**

*DSC 80 Final Project. Data: professional League of Legends games from Oracle's Elixir, 2017–2026.*

---

## Introduction

I picked League of Legends because I already had some prior knowledge about the game, and I'm genuinely interested in digging into how a game I admire (but haven't played too much) actually works.

Quick background if you don't play: two teams of five try to destroy each other's base, and along the way they earn gold and experience to buy items and level up. [Oracle's Elixir](https://oracleselixir.com/) posts stats for pro games from leagues all over the world, including a snapshot of every game at 15 minutes.

My question: **using only what has happened by 15 minutes, how well can we predict which team wins a pro game, and which early advantages matter most?**

Pro games last around 32 minutes, so 15 minutes is about halfway through. If the game state at 15 minutes predicts the winner well, early leads tend to snowball into wins. If it doesn't, comebacks must be pretty common. Coaches care about this when deciding how hard to push the early game, and as a viewer it tells you how much to trust an early lead.

Short version: the game state at 15 minutes picks the winner about 75% of the time. Gold lead by itself already gets 74.4% test accuracy, and adding everything else I tried only pushes that to 75.3%. Along the way I also found that blue side wins about 53% of games, LCK games run a little over a minute longer than LPL games, and my final model does worse on LPL games (74.3%) than LCK games (77.4%).

The raw data has 1,154,592 rows, 12 per game (10 players and 2 teams). After cleaning I had 172,012 team rows from 86,006 games. These are the columns I used:

| Column | Description |
|---|---|
| `gameid` | ID of the game |
| `league` | League or tournament (LCK, LPL, LEC, etc.) |
| `year` | Year the game was played |
| `side` | Blue or Red side of the map |
| `result` | 1 if the team won, 0 if it lost |
| `gamelength` | Game length in seconds |
| `golddiffat15` | Team's gold minus the other team's gold at 15 minutes |
| `xpdiffat15` | Same thing but for experience |
| `csdiffat15` | Same thing but for creep score (minions and monsters killed) |
| `killsat15`, `deathsat15` | Team kills and deaths by 15 minutes |
| `firstblood`, `firstdragon`, `firstherald`, `firsttower` | 1 if the team got it first, otherwise 0 |
| `datacompleteness` | `complete` or `partial`, depending on whether the detailed in-game data was recorded |

---

## Data Cleaning and Exploratory Data Analysis

### Data cleaning

Here's what I did:

1. **Kept only the team rows.** Each game has 10 player rows and 2 team rows. I'm predicting which team wins, so I only needed the team rows.
2. **Kept only `complete` rows.** Some leagues, mostly the LPL and LDL in China, are marked `partial` because their detailed timelines weren't available. Nearly all of their 15-minute stats are missing (more on that in the missingness section), so they can't help here.
3. **Dropped 38 more team rows** that were marked `complete` but still had no 15-minute stats.
4. **Converted `gamelength` to minutes** (`gamelength_min`) since seconds are hard to read.

A small number of rows (somewhere between 40 and 128 depending on the column) are still missing one of the `first...` columns. I left those as missing and count them as "didn't get it" in the model. I also checked that every game ended up with two rows and one winner. Here are the first few rows (some columns only):

| gameid          | league   |   year | side   |   result |   gamelength_min |   golddiffat15 |   xpdiffat15 |   killsat15 |   deathsat15 |   firstblood |   firsttower |
|:----------------|:---------|-------:|:-------|---------:|-----------------:|---------------:|-------------:|------------:|-------------:|-------------:|-------------:|
| TREU/1001490056 | EU CS    |   2017 | Blue   |        1 |            33.72 |           2864 |         2168 |           3 |            0 |            1 |            1 |
| TREU/1001490056 | EU CS    |   2017 | Red    |        0 |            33.72 |          -2864 |        -2168 |           0 |            3 |            0 |            0 |
| TREU/1001490066 | EU CS    |   2017 | Blue   |        0 |            29.7  |          -4520 |        -4241 |           0 |            7 |            0 |            0 |
| TREU/1001490066 | EU CS    |   2017 | Red    |        1 |            29.7  |           4520 |         4241 |           7 |            0 |            1 |            1 |
| TREU/1001490072 | EU CS    |   2017 | Blue   |        0 |            41.08 |            984 |         1094 |           2 |            0 |            1 |            1 |

### Univariate analysis

I only used the blue side's row for these plots, so each game shows up once.

<iframe
  src="assets/uni-golddiff.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

The blue side's gold lead at 15 minutes is roughly bell-shaped and centered a little above zero (median +264), with an SD around 3,000. What surprised me is how spread out it is: only about 28% of games are within 1k gold at 15 minutes, and 9.5% already have a lead of 5k or more.

<iframe
  src="assets/uni-gamelength.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

Games average 32 minutes (median 31.2), with a long tail on the right; the longest one went 95 minutes. Under 10% of games end before 25 minutes, so 15 minutes is still early in almost every game.

### Bivariate analysis

<iframe
  src="assets/bi-golddiff-winrate.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

Win rate goes up smoothly as gold lead goes up. Teams down about 2,750 gold win 18% of the time, and teams up about 2,750 win 82%. The curve is S-shaped, which is part of why I used logistic regression for the baseline.

<iframe
  src="assets/bi-objectives-winrate.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

This one compares teams by how many of first blood, first dragon, first herald and first tower they got. Teams with none of them won 17% of the time, and teams with all four won 83.2%. This is where I got the idea for the `early_objectives` feature.

### Interesting aggregates

Win rate by gold lead at 15 minutes, split by side:

| Gold lead at 15 min |   Blue win rate |   Red win rate |   Share of team rows |
|:----------------|----------------:|---------------:|---------------------:|
| Behind by 3k+   |           0.083 |          0.076 |                0.145 |
| Behind by 1k–3k |           0.272 |          0.251 |                0.212 |
| Within 1k       |           0.505 |          0.495 |                0.284 |
| Ahead by 1k–3k  |           0.749 |          0.728 |                0.212 |
| Ahead by 3k+    |           0.924 |          0.917 |                0.145 |

With a 3k+ lead, teams win over 91% of the time on either side. Within 1k it's about 50/50. Blue also does a little better than red in every row.

Grouped by year (one row per game):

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

Blue's win rate stays between 52% and 55% every year. Games have also gotten shorter, from 35.5 minutes in 2017 to around 31.4 lately. One weird thing I noticed: the 2026 file has 187 games labeled 2027, which I left out of this table.

---

## Assessment of Missingness

### NMAR analysis

I don't think `golddiffat15` is NMAR. Whether it's missing doesn't depend on the value itself: a team that's way ahead isn't any more likely to be missing it than a team that's behind. It's missing because Oracle's Elixir didn't get full game timelines for some leagues, mostly the LPL and LDL, which are marked `partial`. If we had a column saying which data source each league uses and whether that source has timelines, that would explain the missingness, which would make it MAR.

### Missingness dependency

About 10% of the 96,216 games are missing `golddiffat15` (one row per game, `partial` rows included). I ran two permutation tests on that missingness, 500 shuffles each, with α = 0.05.

**League:** I used TVD since `league` is categorical. The observed TVD was **0.917** and the biggest one from the shuffles was only 0.048, so p ≈ 0 and I reject the null. This suggests the missingness **depends on league**: the missing games come almost entirely from a few leagues.

<iframe
  src="assets/missingness-league.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

**Game length:** Here I used the KS statistic. The observed KS was **0.011** (p = 0.20), so I fail to reject the null and there's no evidence that missingness depends on game length. Games average 32.0 minutes in both groups, and the two histograms are basically on top of each other.

<iframe
  src="assets/missingness-gamelength.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>

So dropping these rows mostly removes certain leagues, not certain kinds of games. The downside is that my model really only applies to leagues with full data.

---

## Hypothesis Testing

### Test 1: Does blue side have an advantage?

- **Null hypothesis:** Blue side wins 50% of games.
- **Alternative hypothesis:** Blue side wins more than 50% of games.
- **Test statistic:** Blue side's win proportion, compared to 100,000 simulated Binomial(n, 0.5) draws. α = 0.05.

**Why these choices:** the null is a claim about a proportion, so blue's win proportion is the natural statistic, and simulating fair coin flips shows what it looks like under the null. It's one-sided because blue gets first pick in the draft, so if there's an advantage I'd expect it to go to blue. I use one row per game so each game counts once, and α = 0.05 is the usual cutoff.

Blue won 53.15% of the 86,006 games. None of the simulated win rates got that high, so p ≈ 0 and I reject the null. My guess is that it comes from blue getting first pick in the draft, but this test can't say why.

### Test 2: Game length, LCK vs. LPL

- **Null hypothesis:** LCK and LPL games come from the same distribution of game length.
- **Alternative hypothesis:** They come from different distributions.
- **Test statistic:** Absolute difference in mean game length, \|mean(LCK) − mean(LPL)\|, permutation test with 5,000 shuffles of the league labels. α = 0.05.

**Why these choices:** I didn't have a strong guess about which league would be longer, so the test is two-sided, which is why the statistic is the absolute difference. Game length is numeric, so comparing means is a simple way to compare the leagues, and shuffling the league labels shows what differences look like when league doesn't matter.

LCK games were 1.24 minutes longer on average (33.6 vs. 32.3). The biggest difference in the shuffles was about 0.57 minutes, so p ≈ 0 and I reject the null. LCK and LPL game lengths don't seem to come from the same distribution. That lines up with the LCK being known for slower, more careful games.

---

## Framing a Prediction Problem

This is a **binary classification** problem: predict whether a team wins. The response variable is `result` (1 = win, 0 = loss), since who wins is exactly what my question is about.

**Time of prediction:** the model only uses what's known by the 15-minute mark. `side` is known before the game even starts, and the `...at15` columns and first objectives have almost always happened by then. Anything from later in the game, like final kills or game length, would basically give away the answer, so I left it out.

**Metric: accuracy.** Every game has one winner and one loser, so the classes are exactly 50/50, and predicting a loss as a win is just as bad as the reverse. F1 is more useful when the positive class is rare or one kind of mistake matters more, which isn't the case here. (For the baseline, F1 and accuracy both came out to about 0.744 anyway.)

---

## Baseline Model

The baseline is logistic regression in an sklearn `Pipeline` with two features, **1 quantitative and 1 nominal** (no ordinal features):

- `golddiffat15` (quantitative), standardized
- `side` (nominal), one-hot encoded with one category dropped

### Why I picked these parts

**Logistic regression.** The outcome is just win or lose, and the win rate vs. gold lead plot in the EDA section is S-shaped, which is the exact shape logistic regression fits. It's also simple, so it makes a good starting point, and its coefficients are easy to read (a bigger gold coefficient means gold matters more).

**`golddiffat15`.** Gold is the best single summary of who's ahead at 15 minutes. Kills, farm, towers and objectives all give gold, so one number captures a lot of what happened in the early game. The EDA showed win rate climbing steadily with it, so it should be the strongest feature to start with.

**`side`.** The hypothesis test found that blue wins about 53% of games, so knowing the side should help a little, especially in close games. It's also known before the game even starts, so there's no risk of using information from the future.

**Standardizing gold.** Gold leads are in the thousands, while the one-hot `side` column is just 0 or 1. sklearn's logistic regression has a built-in penalty on coefficient size, and that penalty treats features unevenly if they're on very different scales. Standardizing puts gold on a "number of standard deviations" scale, which keeps it fair and also makes the coefficient easier to interpret.

**One-hot encoding `side` and dropping a category.** `side` is a category, not a number, so it has to be turned into 0/1 columns. With only two sides, one column (`is Red`) already says everything, and keeping both would just be repeating the same information.

**Splitting by game.** This one matters a lot. Each game has two rows that mirror each other (if blue is +2,000 gold and wins, red is −2,000 and loses). If I split rows randomly, one team could land in training and the other in testing, and the model would basically have seen the answer. Splitting by game, 75% train and 25% test, keeps both teams of a game on the same side, so the test accuracy is an honest look at games the model hasn't seen.

| | Accuracy |
|---|---|
| Train | 74.1% |
| Test | 74.4% |

I think that's a decent baseline. It's way better than the 50% you'd get from guessing, and train and test accuracy are almost the same, so it holds up on games it hasn't seen. It's probably too simple though, since gold is the only thing it knows about.

---

## Final Model

### Features added

On top of `golddiffat15` and `side`, I added:

- **`xpdiffat15` and `csdiffat15`** (quantitative): experience and CS leads. A gold lead can come from one lucky fight, but levels and farm are a steadier sign that the whole team is ahead.
- **`killdiffat15`** (quantitative, made from kills − deaths at 15): shows who's winning fights, which gold doesn't fully capture.
- **`early_objectives`** (count from 0 to 4): how many of first blood, first dragon, first herald and first tower the team got. Early objectives give buffs and gold that help a team keep its lead.

In total the final model has 4 quantitative features (`golddiffat15`, `xpdiffat15`, `csdiffat15`, `killdiffat15`), 1 ordinal feature (`early_objectives`) and 1 nominal feature (`side`). The numeric ones are standardized and `side` is one-hot encoded. Standardizing matters here because the `C` penalty shrinks all coefficients the same way, so without it, features on very different scales (gold in the thousands vs. a 0–4 count) would get penalized unevenly. Everything, including making the two new features, happens inside one sklearn `Pipeline`.

### Model selection

I tuned two models with `GridSearchCV` (3 folds, grouped by game so both teams stay in the same fold), using only the training set:

- **Logistic regression**, trying `C` = 0.01, 0.1, 1 and 10. Best was `C = 1` with 75.24% CV accuracy.
- **Random forest**, trying `max_depth` = 8, 12, 16 and `min_samples_leaf` = 50, 200. I tried this because I thought the features might interact (for example, a gold lead meaning more when you also have objectives), which logistic regression can't pick up. Best was `max_depth = 12`, `min_samples_leaf = 200` with 75.16% CV accuracy.

Logistic regression had the higher CV accuracy and is simpler, so **the final model is logistic regression with `C = 1`**.

### Performance

All three on the same test set:

| Model | Train accuracy | Test accuracy |
|---|---|---|
| Baseline (logistic regression, 2 features) | 74.11% | 74.43% |
| **Final (logistic regression, new features)** | **75.24%** | **75.31%** |
| Random forest, new features | 75.48% | 75.33% |

The final model is about 0.9 points better than the baseline on the test set. That's less than I was hoping for. Gold lead already captures most of what matters at 15 minutes. The random forest didn't help either, so the interactions I was looking for don't really seem to be there, and the 15-minute leads mostly just add up.

<iframe
  src="assets/final-confusion-matrix.html"
  width="100%"
  height="440"
  frameborder="0"
></iframe>

---

## Fairness Analysis

**Does the final model do worse on LPL games than on LCK games?**

- **Group X:** test-set games from the LPL (China). **Group Y:** test-set games from the LCK (Korea).
- **Evaluation metric:** accuracy, since every game has exactly one winner and one loser.
- **Null hypothesis:** The model is fair. Its accuracy for LPL and LCK games is roughly the same, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its accuracy is lower for LPL games than for LCK games.
- **Test statistic:** accuracy(LPL) − accuracy(LCK), permutation test with 10,000 shuffles of the league labels. α = 0.05.

I picked this direction because LPL games are shorter, and my guess was that faster games make a 15-minute lead less reliable.

The model got 77.4% on LCK games and 74.3% on LPL games, a gap of about 3.1 points. Only around 1.3% of the shuffles gave a gap that big (p ≈ 0.013), so I reject the null. The model does seem to be less accurate on LPL games. I think the faster LPL style is the reason, but I didn't test that directly, so it could be something else about the two leagues.

<iframe
  src="assets/fairness-null.html"
  width="100%"
  height="500"
  frameborder="0"
></iframe>
