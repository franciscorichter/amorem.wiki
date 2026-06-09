# amore

An R package for the end-to-end relational event modelling
workflow: simulation, case-control sampling, endogenous feature
engineering, model selection, goodness-of-fit, and diagnostics.

```r
remotes::install_github("franciscorichter/amore")
```

The package consolidates four lines of recent methodological work
into a single API:

- **Dyadic REMs** with timing / closure variants and one- or
  two-axis actor frailty. Catalogue follows
  [Juozaitienė & Wit (2024, JRSS-A)](https://doi.org/10.1093/jrsssa/qnae132)
  — 68 endogenous statistics across six families and seven
  variant axes.
- **Relational Hyper Event Models** (RHEMs) with set-valued
  sender / receiver hyperedges, subset-repetition covariates, and
  smooth effects (linear / TVE / NLE / TVNLE) via the case-vs-
  control matrix design of
  [Boschi, Lerner & Wit (2025)](https://arxiv.org/abs/2509.05289).
- **Global covariate effects** — covariates that vary in time
  but are constant across all interacting pairs (temperature,
  time-of-day, residual baseline hazard) — identified through the
  time-shifted partial likelihood of
  [Lembo, Juozaitienė, Vinciotti & Wit (2025, JRSS-C)](https://doi.org/10.1093/jrsssc/qlaf058).
- **Cumulative martingale residual GOF tests** — univariate KS
  for FLE covariates, multivariate Brownian-bridge sup-norm for
  smooth / RE, omnibus Cauchy combination, and an unmodelled-
  statistic test, following
  [Boschi & Wit (2025, Stat & Comp 36:4)](https://doi.org/10.1007/s11222-025-10751-2).

## Wiki pages

| Page | What you'll find |
|---|---|
| [Quick start](Quick-start) | install + 10-line simulate-and-recover example |
| [Simulation](Simulation) | the five dyadic mechanisms, Gillespie vs τ-leap |
| [Endogenous catalogue](Endogenous-catalogue) | 68-stat catalogue, the six variant axes side-by-side |
| [Hyperedge models](Hyperedge-models) | `(I, J, time)` data model + subset repetition + the two simulators |
| [Estimation](Estimation) | case-control sampling, the `rem()` fitter (clogit + degenerate, smooth effects), `compare_models*()`, GOF |
| [Datasets](Datasets) | five bundled REM datasets with event-rate and degree plots |
| [Real-data analysis](Real-data-analysis) | sender-frailty flip, smooth effect curves |
| [Validation experiments](Validation-experiments) | recovery, smooth, scaling, parity |

## At a glance

- **Simulators**: `simulate_relational_events()` (Gillespie +
  τ-leap; `wide = TRUE` emits a ready-to-fit case-1-control table),
  `simulate_hyperedge_events()`,
  `simulate_directed_hyperedge_events()`, and
  `simulate_directed_hyperevents_tvnl()` (directed hyper-events with
  a time-varying sender effect and a non-linear receiver effect) for
  the RHEM stack.
- **Feature engines**: `compute_endogenous_features()` covers the
  full 68-statistic dyadic catalogue — and, via `history_log`,
  computes covariates for sampled non-events *without* letting them
  pollute the event history; `compute_hyperedge_features()` covers
  the hyperedge family.
- **Model fitting**: `rem()` — the unified fitter for preprocessed
  (e.g. `eventnet`) case-control data, with a conditional-logit
  backend (case-k-control) and a degenerate-logistic backend
  (case-1-control) supporting linear / TVE / NLE / TVNLE effects,
  plus `summary()` / `coef()` / `plot()`. `widen_case_control()`
  reshapes a long case-control log into the wide form `rem()`
  expects. The earlier `compare_models()`, `compare_models_smooth()`
  and `compare_models_global()` remain available (superseded by
  `rem()`).
- **GOF**: `gof_univariate()`, `gof_multivariate()`,
  `gof_global()`, `gof_auxiliary()`; plus the pointwise
  `martingale_residuals()`.
- **Preprocessing**: `transform_recency()` for bounded recency
  weights `exp(-δ / 2m)`.
- **Bundled data**: 5 REM datasets spanning 691 → 83,000 events
  and 20 → 1,899 actors (see [Datasets](Datasets)).

## References

- Juozaitienė R., Wit E.C. (2024). *It's about time: revisiting
  reciprocity and triadicity in relational event analysis.*
  JRSS-A 188(4), 1246–1262.
- Boschi M., Lerner J., Wit E.C. (2025). *Beyond Linearity and
  Time-Homogeneity: Relational Hyper Event Models with Time-Varying
  Non-Linear Effects.* arXiv:2509.05289.
- Lembo M., Juozaitienė R., Vinciotti V., Wit E.C. (2025).
  *Relational Event Models with Global Covariates.* JRSS-C.
- Boschi M., Wit E.C. (2025). *Goodness of fit in relational event
  models.* Statistics and Computing 36(4).
