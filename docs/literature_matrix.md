# Literature Matrix

**Project:** Scouted by Men's Standards? Female Representation and Gender Transfer in AI-Assisted Football Scouting  
**Author:** Leonor Baía  
**Status:** Consolidated from the report's Background and Related Work (26 December 2026)

## 1. Purpose and scope

The following matrix organises the eight references used in the report by their relevance to the research problem, experimental methodology and Responsible AI interpretation. It is a synthesis of the literature as discussed in the supplied manuscript, not a new systematic review or an independent bibliographic verification.

The BibTeX keys match the manuscript citations; use the project's `references.bib` for full titles, DOI/URLs and publication metadata. The complete bibliography file was not supplied for this consolidation. No unpublished source details, unverified effect sizes or claims of independent paper review are added.

## 2. Literature matrix

| Reference / BibTeX key | Source type and research focus | Main contribution as used in the report | Relevance to this project | Scope / interpretation caution |
|---|---|---|---|---|
| Zhou et al. (2026) — `zhou2026` | Review of AI-assisted football talent identification | The manuscript reports that all 20 reviewed studies used male-player populations; representativeness and external validation were identified as concerns. | Establishes the motivating evidence gap and the need to test transfer on female players (Main RQ, RQ1). | A review of selected published studies describes the evidence base; it does not establish that every operational scouting system is male-only or fails to transfer. |
| Clausen et al. (2026) — `clausen2026` | Review of elite football performance and injury research | The manuscript reports 722 studies and approximately 7% female participants, indicating underrepresentation beyond AI-specific research. | Supports the broader sociotechnical motivation and the relevance of target-population validation. | Performance and injury research is broader than AI-assisted scouting. The reported participation proportion is not the female share of our dataset or a direct model-bias measure. |
| Systematic review of ML for talent identification in team sports (2026) — `mltalent2026` | Review of machine-learning approaches to team-sport talent identification | Predominantly male study populations and limited external validation are highlighted in the manuscript. | Supports the rationale for explicit female-only evaluation rather than assuming generalisation from source populations (RQ1). | Evidence about team sports is not necessarily specific to women's football or this study's attacking-output target. |
| Song and Kim (2026) — `songkim2026` | Ranking-based women's football talent-identification research | Treats talent identification for goal-scoring analysis as a ranking problem in women's football. | A methodological precedent for evaluating rankings and shortlists rather than only continuous prediction error (RQ2). | Its specific task, data and methods are not automatically equivalent to our cross-provider transfer protocol; it does not establish the effect of progressive female representation. |
| Hudl StatsBomb (2022) — `statsbombwomen` | Industry analysis of analytics and modelling in women's football | Compares gender-unaware, gender-aware and gender-specific expected-goals / expected-pass modelling; the manuscript reports a pooled gender-aware approach performing strongly. | Motivates comparison of pooled-blind and pooled-aware models as a secondary mitigation analysis (RQ3). | Not peer-reviewed; event-level expected-goals/pass modelling is a different task from player-level future attacking-output prediction. Benefits do not necessarily transfer to this setting. |
| McEwan et al. (2026) — `mcewan2026` | Research on talent identification in elite women's soccer | The manuscript uses this work to highlight the need for women-specific scouting and player-development research. | Supports the domain-specific framing and relevance of female-player evaluation (Main RQ). | Women-specific talent-identification research alone does not establish the effectiveness of a particular mixed-gender machine-learning strategy. |
| Suresh and Guttag (2021) — `sureshguttag` | Responsible AI framework for sources of harm across the ML lifecycle | Highlights how representation, measurement and evaluation choices can contribute to harmful outcomes when training and deployment populations differ. | Grounds the provider-compatibility audit, female-only evaluation, representation manipulation and limits on fairness interpretation (RQ1–RQ3). | A conceptual framework identifies potential harm pathways; it does not prove that our model causes harm or that representation is the sole source of observed differences. |
| Rastogi and Joachims (2024) — `rastogijoachims` | Responsible AI research on ranking under limited human attention | The manuscript connects ranking and uncertainty to the allocation of scarce human attention. | Grounds the distinction between ranking quality and shortlist membership, and motivates auditing selection stability (RQ2). | Predicted shortlist membership is a proxy for algorithmic visibility, not observed human review, hiring or recruitment. Ranking changes do not by themselves establish unfairness. |

Reference pointer for the online industry analysis (as recorded in the report bibliography): [Analytics and Modelling in Women's Football — Hudl StatsBomb](https://www.hudl.com/blog/analytics-and-modelling-in-womens-football). Publication year 2022; access date recorded in the manuscript bibliography: 2 December 2026.

## 3. Thematic synthesis

### A. Male-dominated talent identification and external validity

Zhou et al., Clausen et al. and the team-sport ML review establish the motivating gap in the manuscript: female populations are underrepresented in the relevant evidence base. McEwan et al. further supports the importance of women-specific talent-identification research.

**Design implication:** evaluate transfer directly on female players and vary training composition systematically, instead of assuming that models trained on men generalise.

### B. Women-specific and gender-aware football modelling

Song and Kim provides a women's football ranking precedent, while the Hudl StatsBomb industry analysis motivates a comparison between pooled gender-blind and gender-aware modelling.

**Design implication:** assess both ranking and prediction outcomes, and include a secondary gender-aware mitigation experiment. Report the observed results even when they do not support the expected improvement.

### C. Responsible AI, ranking and algorithmic visibility

Suresh and Guttag supplies the broader lifecycle perspective on representation and measurement mismatch. Rastogi and Joachims motivates attention to rankings because they can direct scarce human review toward selected candidates.

**Design implication:** distinguish aggregate performance (MAE, Spearman, NDCG) from which female players appear in predicted shortlists. Evaluate membership with Jaccard, then quantify whether changes exceed an independent resampling reference. A stable NDCG does not imply stable decision outcomes.

## 4. Positioning of the present study

| Literature-motivated concern | Response in the present study |
|---|---|
| Underrepresentation of female players | Six female-training shares (0–100%) at fixed N = 140 and explicit evaluation on held-out female players. |
| Transfer and generalisation | Temporally separated predictors and outcomes; repeated female-only outer folds; consistent models and baselines. |
| Potential benefits of gender-aware models | Secondary pooled-blind versus pooled-aware LightGBM comparison, with explicit design and confounding caveats. |
| Ranking as an allocation of attention | NDCG at top 10% and 20%, Precision/Recall, and shortlist membership overlap. |
| Uncertainty in individual ranking decisions | Independent resampling noise-floor diagnostic (NB03b), supplemented with out-of-fold feature attributions and individual rank movements. |
| Representation and measurement mismatch | Provider compatibility audit, feature harmonisation, domain-shift diagnosis and explicit acknowledgement of perfect gender–provider confounding. |

The manuscript's contribution is a controlled comparison of progressive female representation, predictive transfer, ranking quality and shortlist composition, supplemented by an empirical stability control. It does not claim that the eight cited studies exhaust the literature, that no previous work has studied such a question, or that the results isolate gender or prove fairness.

## 5. Use and maintenance

- Keep this matrix aligned with the actual papers cited in `references.bib` and the report.
- Before submission, confirm the eight citation records (authors, publication year, full titles and identifiers) against the bibliography and original sources.
- Distinguish findings of the cited research from design implications and interpretations of this project's results.
- Keep experimental outcomes and subsequent methodological decisions in [decisions_log.md](decisions_log.md), and the executable study design in [research_design.md](research_design.md).
