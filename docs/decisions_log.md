# Methodological Decision Log

**Project:** Scouted by Men's Standards? Female Representation and Gender Transfer in AI-Assisted Football Scouting  
**Author:** Leonor Baía  
**Status:** Consolidated record — 26 December 2026

This log documents the decisions evidenced by the notebooks and the report. It is a retrospective reconstruction, not a contemporaneous diary or a preregistration. Exact decision dates are not assigned where they were not recorded. The [research design](research_design.md) describes the final operational protocol.

## 1. Scope and data preparation

| Decision | Stage / evidence | Rationale and consequence |
|---|---|---|
| Focus on AI-assisted scouting of female players | Initial research design | Make the deployment population explicit and investigate who is prioritised, not only aggregate prediction error. |
| Use StatsBomb female and openplay male event data | NB00, NB01_1, NB01_2 — data availability | Comparable same-provider, same-season domestic league coverage was not available for this design. Use five competitions per domain; acknowledge perfect gender–provider confounding. |
| Use 2023/24 leagues and NWSL 2023 | NB01 — data selection | Align seasons as closely as available, respecting the NWSL calendar-year format. NWSL exclusion was planned as an optional sensitivity but not executed. |
| Restrict to FW and AM | NB01 — population design | The xG+xA target reflects these roles more directly than many defensive roles. Reduces positional heterogeneity without eliminating taxonomy differences. |
| Use separate H1 and H2 observation windows | NB01 — temporal design | Predict from earlier information and measure later attacking production. Avoid same-window predictor/target overlap. |
| Require at least 450 minutes in both halves | NB01_1 — exploratory threshold audit | Retain a workable population while increasing playing-time exposure. Pre-correction counts at 300/450/600 minutes were 230/178/122; after correction 230/177/120. The threshold is practical rather than an empirically proven precision guarantee. |
| Exclude two postponed Liga F fixtures from H1 features | NB01_1, NB02_1 — data-driven correction | Structural H1 fixtures dated 2024-02-14 occurred after H2 started on 2024-02-03. Recompute valid H1 minutes and eligibility; one previously eligible player (Caroline Møller Hansen, 502.63 → 433.38 minutes) falls below 450. Final female population: 177 rather than 178. |
| Verify the male chronological split | NB01_2 — validation | Male split passed the H1-before-H2 check; no corresponding late H1 correction was required. Final male population: 328. |
| Use H2 xG+xA per 90 as target | NB02 — operational definition | Measure subsequent attacking production in a common rate unit. Not a complete measure of football talent. |
| Preserve provider-specific xG and reconstruct xA from linked shots | NB00, NB02 — compatibility | Source xG models are distinct. Direct pass–shot links support a common xA construct; residual measurement/calibration differences remain possible. |
| Convert spatial coordinates proportionally | NB00, NB02 — technical harmonisation | Match final-third and penalty-area boundaries across 120×80 and 0–100 coordinate systems. Coordinate compatibility does not guarantee identical annotation practices. |
| Remove carry-based variables from both domains | NB00 — semantic blocker | No directly equivalent Carry event was identified in openplay. Avoid a provider-specific proxy that would alter the feature meaning. |
| Exclude actions_in_box_per90 from both domains | NB02_2 — exploratory compatibility decision | A substantial mean-scale mismatch (15.18 vs 5.13) suggested potential event-taxonomy differences. Removed conservatively, not because any gender distribution difference is inherently invalid. Freeze eight common features. |

## 2. Experimental design and follow-up analyses

| Decision | Stage / evidence | Rationale and consequence |
|---|---|---|
| Fix the main training N at 140 | NB03 — main design | Vary female representation without simultaneously changing overall sample size. The smallest female training fold contains 141 players, allowing the female-only condition. |
| Evaluate 0, 10, 25, 50, 75 and 100% female | NB03 — design refinement | Include endpoints and intermediate shares, with an additional 75% level between 50 and 100%. Examine graded transfer rather than an endpoint-only comparison. |
| Use five female-only folds × ten repeats | NB03 — evaluation design | All held-out evaluations concern female players. League-stratified folds balance FW/AM where possible, without target-based stratification. |
| Approximate league × position-family quotas and pair seeds | NB03 — sampling design | Preserve each domain's composition as far as feasible and reduce avoidable variability between representation levels. Pairing is not a complete isolation of representation effects. |
| Compare LightGBM with Ridge and trivial baselines | NB03 — model design | Contrast nonlinear and regularised linear models. Persistence is especially relevant because H1 xG+xA is the historical analogue of the target; the training mean assesses basic predictive gain. |
| Add OLS alongside Ridge | NB03 — post-initial-result diagnostic | Ridge performed well relative to LightGBM. OLS helps distinguish the value of a linear specification from the benefit of regularisation. This was not an a priori model choice. |
| Keep hyperparameters fixed across shares | NB03 — comparison control | Avoid condition-specific tuning effort confounding the data-composition comparison. Linear scaling is trained inside each fold. |
| Assess predictive quality and shortlist decisions separately | NB03, NB04 — analysis structure | MAE and Spearman address predictive transfer; NDCG, Precision/Recall and Jaccard capture ranking quality, relevant-player recovery and membership stability. |
| Use top 10% and 20%, not top 10 or 20 players | NB04 — scope clarification | With 177 female players, these correspond to 18 and 36 candidates. Retain legacy CSV identifiers for compatibility but express cutoffs as percentages in the documentation. |
| Compare gender-blind and gender-aware pooled LightGBM | NB03 — secondary RQ3 design | Include a domain indicator and assess whether it improves target-domain transfer. Full training pools differ in sample size; pooled variants use equal observations but different seeds. This is not a pure ablation. |
| Introduce out-of-fold explainability | NB05 — follow-up analysis | Characterise feature reliance and illustrative player-level changes on the same evaluated models. Verify prediction and shortlist membership consistency with NB03/NB04. |
| Add a feature-space domain classifier | NB06 — follow-up diagnostic | Examine whether the eight-feature space contains domain information. Do not equate domain distinguishability with unfairness or a pure gender effect. |
| Align observed and permuted classification CV | NB06 — validation correction | Use the same 5-fold × 20-repeat procedure for observed and permuted logistic AUC. Corrected result is based on 200 permutations and plus-one correction. |
| Add an independent resampling replicate | NB03b — post-result control | Raw Jaccard changes may reflect different training draws, even without changing female share. Reuse identical outer folds with an independent sample/model seed offset, compare J_cross against J_noise0, and bootstrap repeat-level differences. |
| Use male-only resampling as the noise reference | NB03b — control design | Two 100%-female draws overlap heavily because 140 of 141–142 available players are selected. Reference the male-only baseline rather than a mechanically low female-only noise estimate; the reference is condition-specific. |

## 3. Observed outcomes and resulting interpretation decisions

The numbers below are selected checkpoints from saved notebook outputs, not a new experiment.

### RQ1 — predictive transfer (NB03)

- LightGBM: MAE 0.1493 → 0.1541, Spearman 0.5529 → 0.4913 between 0% and 100% female.
- OLS and Ridge MAE: approximately 0.1383–0.1400 across shares.
- Persistence: MAE 0.1453, Spearman 0.6021. It outperformed LightGBM on both metrics throughout; linear models improved MAE but not consistently Spearman.

**Interpretation:** Hypothesis 1 is not supported as a general monotonic improvement. Cross-domain predictive signal appears transferable within the selected feature space; female-only training is not demonstrated to be superior.

### RQ2 — ranking quality versus composition (NB04, NB03b)

Original paired comparison, 100% versus 0% female training:

| Model | Jaccard top 10% | Jaccard top 20% |
|---|---:|---:|
| LightGBM | 0.3091 | 0.4412 |
| OLS | 0.6140 | 0.6129 |
| Ridge | 0.6218 | 0.6168 |

The ranking quality did not consistently improve. The original Jaccard comparison nevertheless showed changed membership, particularly for LightGBM. The independent resampling control refined this interpretation:

| Model | Cutoff | J_noise0 | J_cross at 100% | Excess change | 95% bootstrap interval |
|---|---|---:|---:|---:|---|
| LightGBM | Top 10% | 0.3583 | 0.3119 | 0.0465 | [-0.0285, 0.1215] |
| OLS | Top 10% | 0.6228 | 0.6122 | 0.0105 | [-0.0758, 0.0925] |
| Ridge | Top 10% | 0.6150 | 0.6200 | -0.0051 | [-0.0915, 0.0796] |
| LightGBM | Top 20% | 0.5148 | 0.4535 | 0.0613 | [0.0313, 0.0893] |
| OLS | Top 20% | 0.7139 | 0.6085 | 0.1054 | [0.0376, 0.1661] |
| Ridge | Top 20% | 0.7189 | 0.6198 | 0.0991 | [0.0260, 0.1667] |

Values are rounded from the displayed summary and therefore differences may vary by 0.0001. All top-10% intervals across nonzero shares included zero. Positive top-20% intervals additionally occurred for LightGBM at 75% and OLS at 50%; the displayed OLS 25% lower bound rounds to 0.0000 and is not treated as clearly positive.

**Interpretation:** Hypothesis 2 is partially supported. There is exploratory evidence of membership changes beyond the male-only reference at top 20%, but insufficient evidence at top 10%. LightGBM is intrinsically more sensitive to resampling in this experiment; linear models have numerically larger excess change at top 20% at 100% female, without a direct inference test of between-model differences. The results do not prove that resampling causes all observed change or isolate a gender effect.

### RQ3 — gender-aware mitigation (NB03)

| Strategy | MAE | Spearman |
|---|---:|---:|
| Male-only | 0.1433 | 0.5722 |
| Female-only | 0.1552 | 0.4987 |
| Pooled-blind | 0.1442 | 0.5743 |
| Pooled-aware | 0.1453 | 0.5708 |

**Interpretation:** Hypothesis 3 is not supported by this comparison. The differences are small; the indicator also identifies provider, and different model seeds prevent a strict single-variable attribution.

### Explainability (NB05)

- xG per 90 ranks first in global feature importance across conditions and models.
- Feature-importance rank correlations from 0% to 100% are 0.2381 (LightGBM) and 0.1667 (both linear models). More stable linear shortlists do not imply more stable importance orderings.
- Amanda Sampedro Bustos illustrates a substantial change in mean LightGBM rank (143.5 → 53.3); key-pass and final-third-pass SHAP contributions become more positive. Her mean rank remains outside the top 18.
- The NB05 OOF prediction parity check with NB03 returned maximum absolute difference 2.22e-16; NB04 membership comparison passed.

**Interpretation:** Explainability describes fitted-model reliance and individual changes, not a causal mechanism or proof that a player entered an actionable shortlist. The noise-floor results qualify attribution of rank changes to representation.

### Domain shift (NB06)

Logistic ROC-AUC 0.6066; LightGBM ROC-AUC 0.6330. None of the 200 null logistic AUCs reached the observed statistic (mean null AUC 0.5020; corrected p = 1/201 ≈ 0.004975).

**Interpretation:** Modest, detectable separability under the row-level exchangeability assumption. Similar marginal distributions do not establish equal conditional predictive relationships; domain classification does not establish fairness.

## 4. Reproducibility and methodological safeguards

- Retain the final eight-feature, 177/328-player input datasets and the NB03 configuration.
- Preserve the original NB03 outputs; NB03b writes separate resampling outputs and does not replace the primary experiment.
- If the inputs, main configuration or model specifications change, regenerate all dependent outputs and invalidate the resampling cache.
- Keep fixed model configurations, recorded seeds and training-fold-only scaling.
- Preserve saved outputs and report both successful and unsuccessful research hypotheses.
- Capture the original Python dependencies with a portable version lock; the Python metadata record 3.12.11, but exact package versions were not recorded in the supplied notebooks.
- The provided NB00 outputs were historical; a clean execution of that version was not independently confirmed. NB01–NB06 and NB03b have saved execution evidence; this documentation does not constitute a fresh end-to-end rerun.

## 5. Remaining limitations and future work

The following were not established or performed in the final study:

- isolating gender from provider and competition effects using aligned same-provider data;
- prospective or multi-season validation, and alternative position or playing-time harmonisation;
- the optional NWSL exclusion sensitivity;
- additional independent resampling replicates and multiple-comparison-adjusted inference;
- causal links between fitted feature reliance, shortlist decisions and actual recruitment outcomes;
- a comprehensive or validated fairness assessment.

These are future-work items, not unreported completed experiments. The main scientific takeaway is that similar aggregate scores can coexist with different player priorities; stability assessment must account for the model's natural resampling variability.
