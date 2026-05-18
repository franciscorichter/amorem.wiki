# Limitations and roadmap

## What the package does well today

- **Dyadic simulator**: composable Gillespie + τ-leap covering the
  full 68-statistic endogenous catalogue across six families and
  seven variant axes (count, binary, exp-decay, time-recent,
  time-first, ordered, interrupted). The simulator and the
  post-hoc engine are parity-tested row-for-row.
- **Hyperedge simulators**: `simulate_hyperedge_events()` (undirected
  multi-actor meetings) and `simulate_directed_hyperedge_events()`
  (two-mode directed events) under linear models on the
  subset-repetition family. Output is a `hyperedge_log()`.
- **Two feature engines**:
  - `compute_endogenous_features()` (dyadic) with a C++ inner loop
    covering the full 68-statistic catalogue.
  - `compute_hyperedge_features()` (hyperedge) with native
    activity / subset-repetition, plus delegation to the dyadic
    catalogue when every row of the log is dyadic.
- **Model comparison**:
  - `compare_models()` for linear AIC tables with optional one- or
    two-axis Gamma frailty (`survival::coxph` / `coxme::coxme`).
  - `compare_models_smooth()` for `linear` / `tve` / `nle` /
    `tvnle` effects via `mgcv::gam`.
  - `compare_models_global()` for global covariate effects
    (`global_smooth` / `global_cyclic` / `global_time`) via the
    time-shifted partial likelihood of Lembo et al. (2025).
- **Diagnostics**: `martingale_residuals()` (pointwise) plus the
  cumulative-residual GOF family `gof_univariate()` /
  `gof_multivariate()` / `gof_global()` / `gof_auxiliary()`
  following Boschi & Wit (2025).
- **Preprocessing**: `transform_recency()` for bounded recency
  weights.
- **Bundled datasets**: three real-world REM datasets ship as
  loadable tables (see [Datasets](Datasets)).

## Honest limitations

### Bipartite closure stats are supported but novel

Both the simulator and the post-hoc engine handle bipartite and
arbitrarily overlapping sender / receiver sets for every
closure-family statistic. Best-practice modelling conventions for
bipartite REMs are less standardised than for one-mode networks;
users should verify that the statistic they request is meaningful
in their domain.

### C++ inner loop covers the full 68-statistic catalogue

Every statistic — count / binary / per-actor / recency / timing
(`time_recent` / `time_first`) / exp-decay / `*_interrupted` /
`*_ordered` — runs on the C++ path. The R fallback is now only
needed for non-catalogue computations the caller defines on top
of the engine. Dispatch is automatic: when every requested stat
is in `cpp_supported_stats()`, the C++ path runs; otherwise the
call falls back to pure R.

### Computational cost of the hyperedge simulators

`simulate_hyperedge_events()` (undirected meetings) and
`simulate_directed_hyperedge_events()` (two-mode directed events)
enumerate every candidate subset of the actor universe per
event. Per-event cost is exponential in the actor count for
large max sizes; practical for $|V| \le 20$ with `max_size <= 4`.

### `global_time` is numerically fragile on small data

`compare_models_global()`'s `global_time` effect type fits a
thin-plate smooth on `(t_k, t_k - H_sr)` where `H_sr` is the
per-dyad time shift. When `shift_scale` is small relative to the
inter-event spacing, the case and shifted-control times become
near-collinear and `mgcv::gam` either converges degenerately
(near-zero smooth variance, AIC ≈ 2) or returns
`NA/NaN/Inf in foreign function call`. The function catches this
and returns `NA` for the affected row rather than failing the
whole call. Workarounds: increase `shift_scale`, try `bs = "cs"`
shrinkage splines, or switch to `mgcv::bam` for stability.

## Recently landed

- Two-axis actor random effects via `coxme::coxme` (#56).
- Smooth-effects (`linear` / `tve` / `nle` / `tvnle`) model
  comparison via `compare_models_smooth()` (#59).
- Hyperedge data model + subset-repetition statistics (#62).
- `compute_hyperedge_features()` engine (#63).
- Hyperedge simulator for undirected meetings (#64).
- C++ count/binary ordered (#66) and timing + exp_decay ordered
  (#68): `cpp_supported_stats()` covers the full 68-statistic
  catalogue.
- Two-mode directed hyperedge simulator
  `simulate_directed_hyperedge_events()` (#69).
- Global covariate effects via the time-shifted partial likelihood
  of Lembo, Juozaitienė, Vinciotti & Wit (2025):
  `compare_models_global()` (#70).
- `transform_recency()` bounded recency-kernel helper (#71).
- `martingale_residuals()` goodness-of-fit diagnostic (#72).
- Cumulative martingale residual GOF tests of Boschi & Wit (2025):
  `gof_univariate()` / `gof_multivariate()` / `gof_global()` /
  `gof_auxiliary()` (#73).
