# Scouted by Men’s Standards?

### Female Representation and Gender Transfer in AI-Assisted Football Scouting

This repository contains the experimental work developed for the **Artificial Intelligence and Society** course.

## Project Overview

AI-assisted scouting can influence which football players receive human attention, yet talent-identification research has historically relied predominantly on male-player data.

This project investigates how increasing female representation in male-dominated training data affects the transferability of AI-assisted football scouting models to female players.

Using public male and female football event data, models will use past player performance to predict **future attacking performance** and generate limited scouting shortlists.

The study focuses not only on predictive performance, but also on whether different levels of female representation change **which female players are prioritised by the model**.

---

## Main Research Question

> **How does increasing female representation in male-dominated training data affect the transferability of AI-assisted football scouting models to female players?**

### Research Questions

**RQ1 — Predictive Transfer**  
How does increasing female representation in the training data affect the prediction of future attacking performance for female players?

**RQ2 — Scouting Consequences**  
How does female representation affect the ranking and top-k selection of female players for scouting?

**RQ3 — Mitigation**  
Can a gender-aware pooled model reduce male-to-female transfer gaps compared with a gender-blind pooled model?

---

## Hypotheses

**H1**  
Increasing female representation in the training data will improve predictive performance on female players.

**H2**  
Increasing female representation will improve female-player ranking quality and may change the composition of top-k scouting shortlists.

**H3**  
A gender-aware pooled model will outperform a gender-blind pooled model when evaluated on female players.

---

## Data

The project uses public football event data from **StatsBomb Open Data**.

The initial female dataset includes:

- FA Women's Super League 2023/24
- Liga F 2023/24
- Frauen-Bundesliga 2023/24
- Serie A Women 2023/24
- NWSL 2023

Male competitions will be selected according to data availability and temporal comparability.

Raw StatsBomb data are not stored directly in this repository.

---

## Temporal Design

Each season is divided chronologically into two periods:

```text
First half of the season
        ↓
Player features
        ↓
Machine-learning model
        ↓
Prediction
        ↓
Second-half attacking performance
```

The first half is therefore treated as past information, while the second half represents future observed performance.

This design helps prevent temporal leakage.

---

## Target

The primary target is **future attacking performance**, rather than an attempt to measure overall football talent.

The intended primary proxy is:

```text
(xG + xA) / 90
```

measured during the second half of the season.

This metric captures attacking production through both shot quality and chance creation.

It does not represent overall talent and does not directly capture defensive contribution, off-ball behaviour, physical potential, tactical context, leadership, or future development potential.

---

## Initial Player Population

The main analysis will focus on comparable attacking and midfield roles, such as:

- Forwards
- Attacking midfielders
- Midfielders

Goalkeepers will be excluded, and defenders will initially remain outside the main experiment because the outcome is based on attacking production.

---

## Data Audit

Before modelling, a data audit will determine whether players have sufficient playing time in both halves of the season.

Candidate minimum playing-time thresholds are:

```text
300 minutes per half
450 minutes per half
600 minutes per half
```

The final threshold will be selected based on the trade-off between sample size and statistical stability.

---

## Experimental Design

Training datasets will contain progressively different levels of female representation.

A tentative design is:

```text
0% female
10% female
25% female
50% female
100% female
```

Models will be evaluated on the same female test population.

Where possible, the total training-set size will be kept approximately constant so that differences are driven by representation rather than simply by increasing the amount of training data.

---

## Evaluation

The project will evaluate three related dimensions.

### Predictive validity

- Mean Absolute Error (MAE)
- Spearman rank correlation

### Ranking quality

- NDCG@K
- Precision@K
- Recall@K

### Scouting shortlist composition

Top-k scouting shortlists generated under different training conditions will be compared to determine whether representation affects which players receive algorithmic priority.

Jaccard similarity may additionally be used to compare shortlist composition across models.

---

## Mitigation

A gender-aware pooled model will be explored as a mitigation strategy.

It will be compared with a gender-blind pooled model to investigate whether explicitly allowing the model to account for the training domain improves transfer to female players while still benefiting from the larger male dataset.

---

## Explainability

SHAP may be used as a secondary diagnostic analysis when substantial ranking differences are observed.

The aim is to identify differences in feature-attribution patterns associated with major ranking changes.

SHAP values will be interpreted as model attribution patterns and not as causal explanations of player performance.

---

## Repository Structure

```text
data/       Raw, intermediate and processed datasets
docs/       Research questions, literature notes and methodological decisions
notebooks/  Experimental notebooks
src/        Reusable Python code
results/    Final tables and figures
```

---

## Current Project Stage

**Step 3 — Data Audit**

Current objectives:

```text
Load the five women's leagues
        ↓
Order matches chronologically
        ↓
Create first-half / second-half splits
        ↓
Calculate player minutes in both periods
        ↓
Group player positions
        ↓
Evaluate 300 / 450 / 600 minute thresholds
        ↓
Select the final study population
```

---

## Responsible AI Perspective

The study does not assume that models trained predominantly on male football are inherently biased or unsuitable for women's football.

Instead, it empirically audits whether patterns learned from male-dominated data transfer reliably to female players.

Particular attention is given to ranking decisions because scouting systems can act as mechanisms for allocating limited human attention. Even small differences in aggregate predictive performance may therefore produce meaningful differences in which players appear in a scouting shortlist.

---

## Reproducibility

Random seeds, model configurations, data-selection rules and experimental conditions will be documented throughout the project.

Processed datasets and derived results will be generated through reproducible scripts whenever possible.
