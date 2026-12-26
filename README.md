# Scouted by Men's Standards?

## Female Representation and Gender Transfer in AI-Assisted Football Scouting

**Leonor Baía** · AI & Society · Master's in Artificial Intelligence (FCUP/FEUP), 2026/27 · Individual assignment

## Project overview

This study investigates how increasing female representation in training data affects AI-assisted football scouting models evaluated exclusively on female players. It considers both predictive performance and the identities of players prioritised for scouting, since similar aggregate ranking quality does not necessarily imply equivalent individual decisions.

**Main research question:** How does increasing female representation in male-dominated training data affect the transferability of AI-assisted football scouting models to female players?

| Research question | Initial hypothesis |
|---|---|
| RQ1 — Predictive transfer | Hypothesis 1: increasing female representation reduces prediction error. |
| RQ2 — Scouting consequences | Hypothesis 2: increasing female representation improves ranking quality and changes shortlist composition. |
| RQ3 — Mitigation (secondary) | Hypothesis 3: a gender-aware pooled model outperforms a gender-blind pooled model. |

H1 and H2 denote the first and second seasonal observation windows, respectively.

## Data and experimental design

| Domain | Provider | Competitions | Season | Final population |
|---|---|---|---|---:|
| Female | StatsBomb Open Data | Women's Super League, Liga F, Frauen-Bundesliga, Serie A Women, NWSL | 2023/24; NWSL 2023 | 177 |
| Male | openplay | Premier League, La Liga, Serie A, Bundesliga, Ligue 1 | 2023/24 | 328 |

The population is restricted to forwards (FW) and attacking midfielders (AM) with at least 450 minutes in both H1 and H2. Two postponed Liga F fixtures played after H2 began were excluded from the H1 predictor window, changing the eligible female population from 178 to 177.

Eight harmonised H1 features are expressed per 90 minutes: shots, xG, shots on target, xA, key passes, passes into the final third, passes into the penalty area and successful dribbles. Carry-based features and actions in the penalty area were excluded because of potential cross-provider measurement incompatibilities. The H2 target is `90 × (xG + xA) / minutes`, a proxy for future attacking production rather than overall talent.

The main representation experiment fixes the training size at 140 players:

| Female share | Female players | Male players |
|---:|---:|---:|
| 0% | 0 | 140 |
| 10% | 14 | 126 |
| 25% | 35 | 105 |
| 50% | 70 | 70 |
| 75% | 105 | 35 |
| 100% | 140 | 0 |

- **Evaluation:** five female-only outer folds × ten repeats; league-stratified with FW/AM balance where possible. Training sampling approximately preserves league × position composition within each source domain.
- **Models:** LightGBM, Ridge and ordinary least squares (OLS; added after the initial results).
- **Baselines:** training-target mean and persistence (each held-out player's H1 attacking output).
- **Metrics:** MAE, Spearman correlation, NDCG at top 10% and 20%, Precision/Recall and Jaccard similarity. The cutoffs correspond to 18 and 36 players.
- **Resampling control (NB03b):** independent training draws/model seeds with unchanged outer folds, comparing shortlist changes against the male-only resampling reference.
- **Mitigation experiment:** four LightGBM strategies (male-only, female-only, pooled-blind and pooled-aware) using their full available training pools rather than the fixed 140-player design.
- **Supporting analyses:** TreeSHAP, standardised linear-model coefficients, individual rank changes and feature-space domain classification.

For the complete protocol and rationale, refer to the documentation below.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── docs/
│   ├── decisions_log.md
│   ├── literature_matrix.md
│   └── research_design.md
├── notebooks/
│   ├── 00_openplay_compatibility_audit.ipynb
│   ├── 01_1_data_audit_female.ipynb
│   ├── 01_2_data_audit_male.ipynb
│   ├── 02_1_feature_engineering_female.ipynb
│   ├── 02_2_feature_engineering_male.ipynb
│   ├── 03_representation_experiments.ipynb
│   ├── 03b_noise_floor.ipynb
│   ├── 04_ranking_evaluation.ipynb
│   ├── 05_explainability.ipynb
│   └── 06_domain_shift_diagnostic.ipynb
├── data/
│   ├── interim/                       # intermediate datasets and caches
│   └── processed/                     # final modelling datasets
│       ├── female_modelling_dataset_450min.parquet
│       └── male_modelling_dataset_450min.parquet
├── results/                          # generated outputs
│   ├── notebook_03/                   # includes NB03b results
│   ├── notebook_04/
│   ├── notebook_05/
│   ├── notebook_06/
│   └── figures/
└── report/                           # final report and LaTeX source, if included
```

The tree describes the full project layout. The availability of intermediate data, generated results and LaTeX source files may vary; intermediate datasets and caches can be regenerated as described below.

## Reproducing the experiments

### 1. Set up the Python environment

The experiments were conducted using Python 3.12.11.
An isolated Python 3.12 environment is recommended.

Install the project dependencies from the repository root:

```bash
python -m pip install -r requirements.txt
python -m pip check
jupyter lab
```

The `requirements.txt` file lists the direct dependencies
required to execute the notebooks.

Exact dependency versions were not recorded. Consequently,
minor numerical differences may arise across software
versions, execution environments or provider data versions.

### 2. Obtain data and execute the notebooks

Raw football event data are accessed through the `statsbombpy` and `openplay` packages. Access, upstream availability and redistribution are subject to the respective provider terms and interfaces. The notebooks generate intermediate and processed datasets in the expected directories. Intermediate datasets and caches need not be distributed because they can be regenerated through the corresponding upstream notebooks.

Start Jupyter in the project root or the `notebooks/` directory. The project supports two execution workflows, depending on the availability of intermediate and processed datasets.

#### Full pipeline

Run the notebooks in the following order, using **Restart Kernel and Run All** for each.

| Order | Notebook | Purpose |
|---:|---|---|
| 1 | 00 | Audit openplay coverage and cross-provider feasibility. |
| 2 | 01_1 | Define and audit the female population and temporal split. |
| 3 | 01_2 | Define and audit the male population and temporal split. |
| 4 | 02_1 | Construct female predictors and target. |
| 5 | 02_2 | Construct male predictors and target; audit and freeze the common feature schema. |
| 6 | 03 | Evaluate predictive transfer (RQ1) and gender-aware mitigation (RQ3). |
| 7 | 03b | Run the independent resampling control for shortlist composition (RQ2). |
| 8 | 04 | Evaluate ranking quality and shortlist membership (RQ2). |
| 9 | 05 | Refit the evaluated models and examine feature attributions and individual rank movements. |
| 10 | 06 | Diagnose feature-space domain separability. |

NB06 can also run independently once the two final datasets exist.

#### Modelling experiments only

When the final processed datasets are available, the downstream experiments can be run without retrieving and preprocessing raw match events. The required input files are:

- `data/processed/female_modelling_dataset_450min.parquet` — 177 rows.
- `data/processed/male_modelling_dataset_450min.parquet` — 328 rows.

From these exact final files, run the notebooks in order using **Restart Kernel and Run All** for each:

`03 → 03b → 04 → 05 → 06`

This workflow reproduces the downstream experimental analysis, not the upstream preprocessing. Avoid stale earlier datasets (especially the pre-correction female population of 178).

### 3. Results, consistency checks and caches

The main base seed is 2026. NB03 writes its experiment configuration, dataset hashes, sampling audit and out-of-fold (OOF) predictions to `results/notebook_03/`. NB03b creates its own independent replicate and resampling summaries in the same directory without replacing NB03 outputs. NB04 reads the primary OOF predictions; NB05 checks prediction correspondence with NB03 and shortlist membership with NB04.

Reuse caches only when they correspond to the same data and configuration. If data, features, sampling or model parameters change, regenerate dependent results and invalidate the NB03b cache `results/notebook_03/noise_floor_replicate_B.csv`. A matching cached row count alone does not establish that the experiment is unchanged.

Saved notebook outputs document the completed experiments. A separate clean end-to-end rerun from provider data was not independently verified; NB00 has historical saved outputs rather than a confirmed clean rerun. Record the original package versions and retain the final input datasets/configuration for stronger reproducibility.

### 4. Report and figures

NB03 and NB04 generate `rq1_predictive_performance.pdf` and `rq2_ranking_and_shortlist.pdf` (plus PNG versions) in `results/figures/`. NB03b additionally generates the noise-floor diagnostic figure.

If compiling the LaTeX report, use REVTeX 4-1, `main.tex`, the corresponding `references.bib` and the two exported figure PDFs. Place the PDFs where the document's `\includegraphics` commands can resolve them, or adjust the relative paths. No notebook rerun is needed merely to compile the report if the final figure PDFs are already available.

## Main findings

| Research question | Findings |
|---|---|
| RQ1 — Predictive transfer | Increased female representation did not consistently improve predictive performance. LightGBM MAE changed from 0.1493 (0%) to 0.1541 (100%); Ridge/OLS MAE was approximately 0.1383–0.1400. Persistence is a strong benchmark (MAE 0.1453; Spearman 0.6021) that outperformed LightGBM. Hypothesis 1 is not supported as a general effect. |
| RQ2 — Scouting consequences | Ranking quality did not consistently improve, but shortlist composition changed. LightGBM exhibited substantial instability even with independent male-only training samples. No excess-change interval was clearly above zero at top 10%; exploratory evidence of additional change emerged at top 20%, including for all three models under female-only training. Hypothesis 2 is partially supported. |
| RQ3 — Mitigation | The aware pooled LightGBM was slightly worse than the blind model (ΔMAE +0.0011; ΔSpearman −0.0035). Hypothesis 3 is not supported by this comparison. The pooled variants use different seeds, and the indicator also identifies provider. |
| Explainability | xG per 90 is the leading global feature for all models, but the importance order and individual player ranks change. More stable linear-model shortlists do not imply more stable feature-importance rankings. |
| Domain shift | Logistic Regression AUC 0.6066 and LightGBM AUC 0.6330; the corrected logistic permutation test gives p = 1/201 ≈ 0.004975. The domains show modest but detectable separability under the assumptions of the diagnostic. |

**Shortlist changes beyond resampling:** at the top 20%, comparing 0% with 100% female training, the estimated excess changes were 0.0613 for LightGBM, 0.1054 for OLS and 0.0991 for Ridge, with their 95% bootstrap intervals above zero. The top-10% intervals included zero. These estimates compare observed changes against a male-only resampling reference; they do not isolate a causal gender effect.

The main Responsible AI implication is that stable ranking quality does not guarantee stable individual scouting priorities. Shortlist stability should be evaluated alongside aggregate metrics.

## Limitations

- Gender and provider are perfectly confounded; xG models, event annotation, position taxonomies and competition context may differ.
- The NWSL calendar-year mismatch and playing-time definitions limit comparability. Alternative position/time harmonisation and the NWSL-exclusion sensitivity were not tested.
- H2 eligibility conditions the analysis on future playing availability. The sample is restricted to attacking positions and the target is not a comprehensive talent measure.
- Repeated CV reuses the same players; bootstrap intervals do not describe independent population-level uncertainty.
- The resampling control uses a single additional replicate and no multiple-comparison adjustment. Its excess-change evidence is exploratory. The male-only reference does not represent every condition's possible sampling variability.
- RQ3 uses unequal training sizes across strategies and distinct pooled-model seeds; it is not a strict single-variable ablation.
- SHAP and coefficient attributions describe fitted models, and individual examples are illustrative. The domain permutation test assumes row-level exchangeability and does not account for team or league clustering.
- The results do not demonstrate causality, fairness, generalisation to later seasons or real recruitment outcomes.

## Documentation

- [Research design](docs/research_design.md) — study protocol, eligibility, feature definitions, experimental configurations and evaluation.
- [Methodological decision log](docs/decisions_log.md) — rationale for design choices, data-driven refinements, selected results and interpretation limits.
- [Literature matrix](docs/literature_matrix.md) — references and their relevance to the research questions.

The report and its bibliography provide the scientific narrative and full citations. The notebooks provide the detailed implementation and saved experimental evidence.
