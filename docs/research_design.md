# Research Design and Experimental Protocol

**Project:** Scouted by Men's Standards? Female Representation and Gender Transfer in AI-Assisted Football Scouting  
**Author:** Leonor Baía  
**Course:** AI & Society — University of Porto  
**Status:** Final, as implemented (26 December 2026)

This document describes the implemented study, including refinements introduced during the project. It is not a preregistration. The [decision log](decisions_log.md) distinguishes initial design choices, data-driven decisions and follow-up analyses. The notebooks define the executable protocol; the report provides scientific interpretation.

## 1. Research problem and objectives

Football talent-identification research has historically relied heavily on male players. A model trained on men's football may retain predictive accuracy on women's football but prioritise different female players. As shortlists can determine which candidates receive scarce human attention, aggregate predictive and ranking metrics alone do not describe the consequences of deploying a model in the target domain.

The study investigates whether varying the female share of a fixed-size training sample affects:

- prediction of subsequent attacking production on female players;
- ranking quality and shortlist membership;
- fitted-model behaviour and individual player priorities.

The study concerns cross-domain transfer, not a causal estimate of gender effects or a direct fairness test.

### Research questions and initial hypotheses

| Question | Initial expectation |
|---|---|
| Main RQ: How does increasing female representation in male-dominated training data affect the transferability of AI-assisted football scouting models to female players? | Increasing female representation may improve transfer and alter decision outcomes. |
| RQ1 — Predictive transfer: How does increasing female representation affect the prediction of future attacking performance for female players? | Hypothesis 1: predictive error decreases as female representation increases. |
| RQ2 — Scouting consequences: How does female representation affect ranking and top-k selection of female players? | Hypothesis 2: ranking quality improves and shortlist composition changes. |
| RQ3 — Mitigation (secondary): Can a gender-aware pooled model improve female-player transfer relative to a gender-blind pooled model? | Hypothesis 3: including a gender indicator improves pooled-model transfer. |

H1 and H2 refer exclusively to the two season observation windows, not to hypothesis numbers.

## 2. Data and eligibility

| Domain | Provider | Competitions | Season | Final population |
|---|---|---|---|---:|
| Female | StatsBomb | Women's Super League, Liga F, Frauen-Bundesliga, Serie A Women, NWSL | 2023/24; NWSL 2023 | 177 |
| Male | openplay | Premier League, La Liga, Serie A, Bundesliga, Ligue 1 | 2023/24 | 328 |

The NWSL follows a calendar-year schedule. Regular-season fixtures were retained; postseason fixtures were excluded. Eligibility was determined per player and league, restricting the study to forwards (FW) and attacking midfielders (AM), identified from dominant H1 position. A minimum of 450 minutes was required in each observation window. These roles most directly reflect the attacking target.

### Temporal separation

- **H1:** construct predictors from the earlier part of the season.
- **H2:** measure subsequent attacking output.
- Female split initially defined by matchweek. Two postponed Liga F H1 matches (IDs 3911306 and 3911307, played 14 February 2024) occurred after the first H2 fixture (3 February 2024). They were excluded from the H1 feature window, not reassigned to H2. Valid H1 minutes and eligibility were recomputed.
- Male split defined by calendar date; the temporal audit confirmed that all H1 matches preceded H2 within each league.

After correction, female eligibility at minimum thresholds of 300, 450 and 600 minutes was 230, 177 and 120, respectively. Before correction, the corresponding counts were 230, 178 and 122. The selected 450-minute threshold balances sample retention with playing-time exposure; it does not guarantee precise per-90 estimates.

The final female sample contains 158 FW and 19 AM; the male sample contains 199 FW and 129 AM. This difference is relevant to domain interpretation, including potential provider position-taxonomy effects.

## 3. Feature harmonisation and target

The final predictors are computed using H1 events only and normalised per 90 valid minutes.

| Feature identifier | Football construct |
|---|---|
| `shots_per90` | Shot volume |
| `xG_per90` | Expected goals |
| `shots_on_target_per90` | Shots on target |
| `xA_per90` | Expected assists |
| `key_passes_per90` | Chance creation through key passes |
| `passes_into_final_third_per90` | Final-third passing |
| `passes_into_penalty_area_per90` | Penalty-area passing |
| `successful_dribbles_per90` | Successful dribbles |

Provider-specific xG models are retained. Expected assists are reconstructed from the xG of shots linked to assisting passes. Spatial boundaries are converted proportionally between StatsBomb's 120 × 80 coordinates and openplay's 0–100 coordinates.

Carry-based features were excluded because no directly equivalent event was identified. The candidate `actions_in_box_per90` was subsequently removed from both domains after a comparability audit (means about 15.18 for female/StatsBomb and 5.13 for male/openplay). Differences alone are not proof of provider bias; this was a conservative response to potential measurement incompatibility.

The target `target_xG_xA_per90` is:

$$
y_i = 90\frac{xG_{i,H2}+xA_{i,H2}}{\mathrm{minutes}_{i,H2}}.
$$

It is a proxy for future attacking production, not a comprehensive measurement of talent or player value.

## 4. Main representation experiment — RQ1 and RQ2

### Controlled training composition

The total training size is fixed at 140 players in every condition.

| Female share | Female players | Male players | Total |
|---:|---:|---:|---:|
| 0% | 0 | 140 | 140 |
| 10% | 14 | 126 | 140 |
| 25% | 35 | 105 | 140 |
| 50% | 70 | 70 | 140 |
| 75% | 105 | 35 | 140 |
| 100% | 140 | 0 | 140 |

The 505 eligible observations constitute the source populations, not the size of each training set.

### Repeated female-only cross-validation

1. Construct five outer folds exclusively from the female population, stratified by league and selected to balance AM counts.
2. Repeat the fold assignment ten times. Each repeat evaluates all 177 female players exactly once, with 35–36 players per test fold.
3. For each repeat and fold, exclude female test players from training. Sample the required number of female and male observations without replacement, approximately preserving the joint league × position-family proportions within each source domain (largest-remainder quotas).
4. Use paired sampling and model seeds across representation conditions, holding model specifications fixed. Fold seeds depend on the base seed and repeat; the main base seed is 2026.
5. Predict the H2 target and retain out-of-fold (OOF) predictions. Compute metrics on the complete female OOF population within each repeat, then summarise across repeats.

This is retrospective cross-player validation with temporal separation of predictors and targets, not a prospective evaluation on a new season.

### Models and baselines

| Model | Purpose | Specification |
|---|---|---|
| LightGBM | Primary nonlinear model | 180 trees, learning rate 0.03, 15 leaves, maximum depth 4, minimum child samples 10, subsample and column-subsample parameters 0.90, L2 parameter 1.0; remaining settings as in NB03. |
| Ridge | Regularised linear comparator | StandardScaler + Ridge(alpha=1.0). |
| OLS (LinearRegression) | Diagnostic linear comparator, added after initial results | StandardScaler + unregularised linear regression. |
| Mean | Condition-specific trivial benchmark | Mean H2 target in the current training set. |
| Persistence | Condition-invariant historical benchmark | Held-out player's H1 xG/90 + xA/90. |

Scaling is fitted exclusively on the current training set. No condition-specific tuning is performed. The H1–H2 association is descriptive target stability, not a theoretical noise ceiling.

### Evaluation measures

| Question | Measure | Interpretation |
|---|---|---|
| RQ1 | MAE | Average absolute error in xG+xA per 90; lower is better. |
| RQ1 | Spearman correlation | Agreement of the predicted and observed player ordering; higher is better. |
| RQ2 | NDCG@10%, NDCG@20% | Ranking quality near the top using continuous observed H2 relevance; higher is better. |
| RQ2 | Precision/Recall at each cutoff | Relevant players are the actual H2 top 20%; precision measures the fraction of selected players who are relevant, recall the fraction of relevant players selected. |
| RQ2 | Jaccard against actual top lists | Membership agreement between predictions and actual H2 ranking at the matching cutoff. |
| RQ2 | Jaccard against the 0% condition | Membership stability relative to the same model's male-only predicted shortlist; not ranking quality. |

The cutoffs are ceil(0.10 × 177) = 18 and ceil(0.20 × 177) = 36 players. Shortlist ties are resolved by ascending player ID. Recall at the top 10% cannot exceed 0.5 under the actual-top-20% relevance definition. Legacy CSV names such as `predicted_top10` refer to percentages, not ten players.

The 95% percentile bootstrap intervals (5,000 resamples) are calculated over ten repeated-CV results. They describe variation over the evaluation procedure on the same population; they are not independent population-level confidence intervals.

## 5. Resampling noise-floor control — NB03b

This follow-up analysis was introduced after observing shortlist changes in the original experiment. It tests whether observed changes exceed a measured reference of intrinsic sampling/model variability.

- **Replicate A:** the original NB03 predictions.
- **Replicate B:** repeat the six representation conditions using identical outer folds, fixed hyperparameters and independent training draws/model seeds (seed offset 7,777).
- Each replicate contains 31,860 OOF predictions for the three regression models, excluding baselines.
- Check identical keys, female test folds and observed targets before computing shortlists.

For female share c, define A0 and B0 as the respective male-only predicted shortlists and Ac and Bc as the shortlists at share c.

| Quantity | Definition |
|---|---|
| J_paired | Jaccard(A0, Ac): original paired experiment |
| J_noise0 | Jaccard(A0, B0): resampling reference |
| J_cross | Jaccard(A0, Bc): cross-condition independent comparison |
| J_noise_same_level | Jaccard(Ac, Bc): variability at share c |
| excess_change | J_noise0 − J_cross |

Positive excess change indicates lower overlap than the male-only resampling reference. The bootstrap interval is computed from paired repeat-level differences. An interval crossing zero gives insufficient evidence of an excess change; it does not establish that representation has no effect.

The reference is the 0%-female condition because the female-only samples select 140 of approximately 141–142 eligible training players per fold. Same-level variation at 100% is therefore constrained by sample overlap. The control includes changes in model seeds as well as training samples, uses one additional replicate, and has no multiple-comparison adjustment.

## 6. Gender-aware mitigation — RQ3

Secondary LightGBM comparison using the female test folds and complete available training pools:

| Strategy | Training observations | Features |
|---|---|---|
| Male-only | All 328 male players | Eight common features |
| Female-only | Female training fold (141–142 players) | Eight common features |
| Pooled-blind | Male pool + female training fold (469–470 players) | Eight common features |
| Pooled-aware | Same pooled observations | Eight features + binary gender/domain indicator |

Unlike the main experiment, training size is not fixed. Pooled strategies share observations but have strategy-specific seeds; this is not a strict single-variable ablation. MAE and Spearman are the reported metrics. Gender and provider are perfectly confounded.

## 7. Supporting analyses

### Explainability (NB05)
Recreate the NB03 models using the same seeds, folds and training inputs. Verify correspondence of OOF predictions and NB04 shortlist membership. Use out-of-fold TreeSHAP for LightGBM and standardised coefficients / individual feature contributions for OLS and Ridge. Examine global importance, importance-rank stability across shares, and illustrative player-level rank changes. SHAP is an attribution of a fitted model, not a causal estimate; standardised coefficient magnitude and mean absolute SHAP are different importance measures.

### Domain shift (NB06)
Classify the two observed domains from the eight H1 features using Logistic Regression and LightGBM, with repeated stratified 5-fold × 20-repeat CV. Evaluate ROC-AUC and balanced accuracy; inspect marginal differences and feature reliance. A 200-permutation test for Logistic Regression repeats the same CV procedure on permuted labels, using the plus-one p-value correction. Row-level exchangeability may be affected by team/league clustering. Domain predictability is not a fairness metric and does not establish conditional equivalence or inequality.

### Sensitivity
The highest female H2 target was excluded in an additional NB03 run. The optional NWSL-exclusion run was not performed. Alternative position harmonisation and playing-time-clock definitions were not evaluated experimentally.

## 8. Execution and validation

Run order: 00 → 01_1 → 01_2 → 02_1 → 02_2 → 03 → 03b → 04 → 05 → 06. NB03b reads NB03 outputs and does not modify the original experiment; NB06 can run after both feature-engineering notebooks.

Key interfaces:
- `data/processed/female_modelling_dataset_450min.parquet`, `male_modelling_dataset_450min.parquet`
- `results/notebook_03/experiment_config.json`, `representation_oof_predictions.csv`
- `results/notebook_03/noise_floor_summary.csv`, `noise_floor_jaccard_by_repeat.csv`
- `results/notebook_04/shortlist_membership.csv`

The NB03 configuration records the seed, feature list, population sizes, training design and dataset hashes. NB05 verifies OOF prediction identity and membership. If inputs or model specifications change, regenerate downstream results and invalidate the NB03b cached replicate B rather than relying on its row count alone.

The supplied notebook metadata record Python 3.12.11; exact package versions must be captured from the original environment. The notebooks are the primary source for detailed model parameters, checks and output schemas.

## 9. Interpretation boundaries

- Gender, provider and competition context cannot be disentangled with the selected datasets.
- The eight-feature space and attacking target are not complete descriptions of football ability.
- Retrospective H2-minute eligibility conditions the analysis on future availability.
- Different position taxonomies, season calendars, playing-time clocks and event-recording practices limit comparability.
- Repeated CV does not create independent player populations; resampling controls are conditional on this dataset and protocol.
- Changes in predicted priorities do not directly establish actual scouting opportunities, unfairness or causal gender effects.

For the literature underpinning these choices, see [literature_matrix.md](literature_matrix.md). For the evolution of the protocol and selected results, see [decisions_log.md](decisions_log.md).
