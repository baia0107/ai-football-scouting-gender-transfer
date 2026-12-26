# Scouted by Men's Standards? Female Representation and Gender Transfer in AI-Assisted Football Scouting

Leonor Baía — AI & Society (MIA, FCUP/FEUP), individual assignment, 2026/27.

**Research question.** How does increasing female representation in male-dominated training data affect the transferability of AI-assisted football scouting models to female players?

| | Question | Hypothesis |
|---|---|---|
| RQ1 | Predictive transfer to female players | H1: female share ↑ ⇒ MAE ↓ |
| RQ2 | Ranking quality and top-k shortlist composition | H2: female share ↑ ⇒ NDCG@K ↑ and shortlist composition changes |
| RQ3 | Gender-aware vs gender-blind pooled model | H3: aware outperforms blind |

## Design in one paragraph

Predictors are 8 per-90 features from the first half of a season (H1); the target is future attacking output in H2, `(xG+xA)/minutes×90` (a proxy for attacking production, not talent). Population: FW/AM players with ≥450 minutes in both halves — **177 women** (StatsBomb Open Data: WSL, Liga F, Frauen-Bundesliga, Serie A Women, NWSL 2023) and **328 men** (openplay, 2023/24: Premier League, La Liga, Serie A, Bundesliga, Ligue 1). Two postponed Liga F fixtures played after H2 started were removed from the H1 window (178 → 177). Training size is fixed at 140 players; female share is 0/10/25/50/75/100%; evaluation is always on female players (5 folds × 10 repeats, stratified by league). Models: LightGBM, Ridge, OLS (added after the first results); baselines: training mean and H1 persistence.

## Repository structure

```
notebooks/
  00_openplay_compatibility_audit.ipynb   feasibility of the male provider
  01_1_data_audit_female.ipynb            female population, H1/H2 split, temporal-leakage audit
  01_2_data_audit_male.ipynb              male population
  02_1_feature_engineering_female.ipynb   female features + target
  02_2_feature_engineering_male.ipynb     male features + target; freezes the 8-feature schema
  03_representation_experiments.ipynb     RQ1 and RQ3
  03b_noise_floor.ipynb                   resampling noise floor for shortlist overlap (supports RQ2)
  04_ranking_evaluation.ipynb             RQ2: NDCG, precision/recall, shortlist composition
  05_explainability.ipynb                 SHAP / coefficients, rank movements
  06_domain_shift_diagnostic.ipynb        male/openplay vs female/StatsBomb classifier
report/main.tex                           LaTeX source (revtex4-1); needs references.bib
results/                                  CSV outputs per notebook and figures (generated)
data/                                     NOT included (see below)
requirements.txt
```

## How to reproduce

1. `pip install -r requirements.txt` (versions were not captured; run `python -m pip freeze > requirements-lock.txt` in your environment to record them).
2. Run the notebooks **in this order**, each with *Restart Kernel and Run All*, from the project root or `notebooks/`:
   `00 → 01_1 → 01_2 → 02_1 → 02_2 → 03 → 03b → 04 → 05 → 06`
   (06 only needs the two final parquet files from 02_1/02_2.)
3. Raw data are fetched through `statsbombpy` (open data) and `openplay`; intermediate files go to `data/interim`, final modelling datasets to `data/processed`. Event caches are reused when present.
4. Figures for the report are written by NB03/NB04 to `results/figures/` (PDF + PNG); the noise-floor figure by NB03b.

Seeds are fixed (`RANDOM_SEED = 2026`). NB05 re-fits the models and asserts that its predictions reproduce NB03's out-of-fold predictions.

## Main findings (as reported in the notebooks)

- **RQ1.** More female data did not consistently lower error: LightGBM MAE 0.149 (0%) → 0.154 (100%); Ridge/OLS ≈ 0.138–0.140 and stable. H1 is not supported as a general effect. H1 persistence (MAE 0.145, Spearman 0.602) is a strong benchmark that LightGBM does not beat.
- **RQ2.** Ranking quality (NDCG@10%/20%) does not improve systematically with female share. Shortlist overlap with the 0% shortlist falls (LightGBM top-10% Jaccard 0.54 → 0.31), but `03b_noise_floor` shows that two independent 0% draws overlap only 0.36 (LightGBM) / 0.62 (OLS, Ridge) at the top 10%, so no excess change is detectable there. At the top 20% a small excess change appears at high female shares (≈0.06 LightGBM, ≈0.10 OLS/Ridge at 100%). LightGBM shortlists are unstable even at constant composition.
- **RQ3.** The gender-aware pooled LightGBM is marginally worse than the blind one (ΔMAE +0.0011, ΔSpearman −0.0035); H3 is not supported.
- **Domain shift.** A domain classifier reaches AUC ≈ 0.61 (logistic) / 0.63 (LightGBM): modest but detectable separability.

## Limitations

Gender and data provider are perfectly confounded (different xG models and position taxonomies); results describe male/openplay → female/StatsBomb transfer, not a pure gender effect. NWSL uses the 2023 calendar-year season. Eligibility requires ≥450 minutes in H2 (survivorship). The repeated-CV bootstrap intervals reuse the same 177 players and are not population-level confidence intervals. Hyperparameters were fixed, not tuned. Case studies are illustrative extremes. Nothing here establishes causality, fairness, or real recruitment outcomes.
