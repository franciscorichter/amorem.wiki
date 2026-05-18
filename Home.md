# amore

An R package for the end-to-end relational event modelling workflow:
simulation, case–control sampling, endogenous feature engineering,
model selection, and inference.

`amore` covers three complementary lines in the relational-event
literature:

- **Dyadic REMs** with timing/closure variants and actor-heterogeneity
  corrections (single- and two-axis frailty). The catalogue follows
  [Juozaitienė & Wit (2024, JRSS-A)](https://doi.org/10.1093/jrsssa/qnae132)
  — 68 endogenous statistics across six families and seven variant
  axes (count, binary, exp-decay, time-recent, time-first, ordered,
  interrupted).
- **Relational Hyper Event Models (RHEMs)** with set-valued sender /
  receiver hyperedges, subset-repetition covariates, and smooth
  effects (time-varying, non-linear, and joint TVNLE via tensor
  product bases). Implementation follows
  [Boschi, Lerner & Wit (2025)](https://arxiv.org/abs/2509.05289).
- **Global covariate effects** that vary in time but are constant
  across all interacting pairs (temperature, time-of-day, the
  residual baseline hazard), identified through a time-shifted
  partial likelihood. Implementation follows
  [Lembo, Juozaitienė, Vinciotti & Wit (2025, JRSS-C)](https://doi.org/10.1093/jrsssc/qlaf058).
- **Goodness-of-fit testing** via the cumulative martingale residual
  process: univariate Kolmogorov-Smirnov tests for FLE covariates,
  multivariate Brownian-bridge sup-norm tests for smooth/RE
  effects, an omnibus Cauchy-combination test, and a test for
  auxiliary statistics not in the model formulation. Implementation
  follows [Boschi & Wit (2025, Stat & Comp 36:4)](https://doi.org/10.1007/s11222-025-10751-2).

Both engines share the same case–control inference machinery. The
simulator and the post-hoc feature engine emit row-for-row identical
columns on shared event logs; a brute-force parity suite verifies
this on every release.

## Wiki pages

1. **[Quick start](Quick-start)** — install and a 10-line worked
   example.
2. **[Simulation](Simulation)** — the five dyadic simulator modes
   plus the hyperedge simulator for multi-actor meetings.
3. **[Endogenous catalogue](Endogenous-catalogue)** — the 68-stat
   dyadic table plus the hyperedge-native subset-repetition family.
4. **[Estimation](Estimation)** — case–control sampling, the
   linear `compare_models()` helper, and `compare_models_smooth()`
   for time-varying / non-linear / joint TVNLE effects.
5. **[Hyperedge models](Hyperedge-models)** — the `(I, J, time)`
   data model, the subset-repetition family, and the hyperedge
   simulator for undirected meetings.
6. **[Validation experiments](Validation-experiments)** — five
   end-to-end correctness experiments on the dyadic engine.
7. **[Datasets](Datasets)** — the three bundled REM datasets and
   their provenance.
8. **[Real-data analysis](Real-data-analysis)** — continuous vs
   interrupted timing, actor random effects (one- and two-axis),
   smooth effect curves.
9. **[Limitations and roadmap](Limitations-and-roadmap)** —
   what works, what is open, and what is next.

## At a glance

- **Dyadic simulator**: `simulate_relational_events()` — Gillespie
  + τ-leap, every catalogue statistic generatable.
- **Hyperedge simulator**: `simulate_hyperedge_events()` — multi-
  actor meetings with subset-repetition covariates.
- **Feature engines**:
  - `compute_endogenous_features()` — dyadic, with a C++ inner
    loop covering the full 68-statistic catalogue.
  - `compute_hyperedge_features()` — hyperedge-native subset
    repetition + delegated dyadic stats.
- **Model comparison**:
  - `compare_models()` — linear AIC table, optional Gamma frailty
    (`survival::coxph` for one axis, `coxme::coxme` for two).
  - `compare_models_smooth()` — GAM with linear / TVE / NLE /
    TVNLE effect choices per stat.
  - `compare_models_global()` — time-shifted partial likelihood
    for global covariate effects (`global_smooth`, `global_cyclic`,
    `global_time`), following Lembo et al. (2025).
- **Diagnostics**: `martingale_residuals()` for case-control fits;
  `gof_univariate()` / `gof_multivariate()` / `gof_global()` /
  `gof_auxiliary()` for the formal GOF tests of Boschi & Wit (2025).
- **Preprocessing**: `transform_recency()` for bounded recency
  weights `exp(-δ / 2m)`.
- **Tests**: 3,000+ assertions, including a row-for-row parity
  suite between the dyadic simulator and the post-hoc engine.

## References

- Juozaitienė R., Wit E.C. (2024). *It's about time: revisiting
  reciprocity and triadicity in relational event analysis*. JRSS-A
  188(4), 1246–1262.
- Boschi M., Lerner J., Wit E.C. (2025). *Beyond Linearity and
  Time-Homogeneity: Relational Hyper Event Models with Time-Varying
  Non-Linear Effects*. arXiv:2509.05289.
- Lembo M., Juozaitienė R., Vinciotti V., Wit E.C. (2025).
  *Relational Event Models with Global Covariates*. JRSS-C.
- Boschi M., Wit E.C. (2025). *Goodness of fit in relational event
  models*. Statistics and Computing 36(4).
