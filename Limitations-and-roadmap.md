# Limitations and roadmap

## What the package does well today

- **Dyadic simulator**: composable Gillespie + τ-leap covering the
  full 68-statistic endogenous catalogue across six families and
  seven variant axes (count, binary, exp-decay, time-recent,
  time-first, ordered, interrupted). The simulator and the
  post-hoc engine are parity-tested row-for-row.
- **Hyperedge simulator**: `simulate_hyperedge_events()` generates
  undirected multi-actor meetings under linear models on the
  subset-repetition family. Output is a `hyperedge_log()`.
- **Two feature engines**:
  - `compute_endogenous_features()` (dyadic) with a C++ inner loop
    covering 46/68 stats (timing, exp-decay, interrupted families).
  - `compute_hyperedge_features()` (hyperedge) with native
    activity / subset-repetition, plus delegation to the dyadic
    catalogue when every row of the log is dyadic.
- **Model comparison**:
  - `compare_models()` for linear AIC tables with optional one- or
    two-axis Gamma frailty (`survival::coxph` / `coxme::coxme`).
  - `compare_models_smooth()` for `linear` / `tve` / `nle` /
    `tvnle` effects via `mgcv::gam`.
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

### No global-effect inference

Because the global multiplier cancels in the partial-likelihood
ratio, $\beta_g$ is not identifiable from case–control output
alone. Full-likelihood inference (or auxiliary information such
as the realised time grid) is required and is not yet provided.

### No native time-varying *dyadic* covariates

The global covariate API is piecewise constant in time and shared
across dyads. Dyad-time grids (e.g. dyad-specific seasonality)
would require an extended API.

### C++ inner loop covers 46/68 stats

Count, binary, per-actor, recency, timing (`time_recent` /
`time_first`), exp-decay, and the 20 `*_interrupted` variants are
all on the C++ path. The 22 `*_ordered` variants
(count_ordered / binary_ordered / time_recent_ordered /
time_first_ordered / exp_decay_ordered, for each of four closure
families) still take the pure-R path. The dispatch is automatic:
when every requested stat is in `cpp_supported_stats()`, the C++
path runs; otherwise the call falls back to pure R.

### Hyperedge simulator is undirected only

`simulate_hyperedge_events()` produces undirected meetings
(`J = character(0)` on every row). Two-mode directed hyperedges —
e.g. authors citing papers as in
[Boschi, Lerner & Wit (2025)](https://arxiv.org/abs/2509.05289)
Section 5 — can still be **analysed** by building the hyperedge
log externally and running `compute_hyperedge_features()` +
`compare_models_smooth()`, but the package does not yet generate
them. Two-mode hyperedge generation is on the roadmap.

### Computational cost of the hyperedge simulator

The hyperedge simulator enumerates every candidate subset of
`actors` of size `min_size..max_size`. Per-event cost is
$O\!\left(\sum_{s=\text{min}}^{\text{max}}\binom{|V|}{s}\right)$.
Practical for $|V| \le 20$ with `max_size <= 4`.

## Near-term roadmap

1. **Two-mode directed hyperedge simulator** for citation-style
   data (paper Section 5).
2. **C++ coverage for the 22 ordered variants** — the last
   catalogue gap on the C++ side; closes
   `cpp_supported_stats()` at 68/68.
3. **Full-likelihood path for $\beta_g$**.
4. **Dyad-time-grid covariate API** for time-varying dyadic
   exogenous effects.

## Recently landed

- Two-axis actor random effects via `coxme::coxme` (#56).
- Smooth-effects (`linear` / `tve` / `nle` / `tvnle`) model
  comparison via `compare_models_smooth()` (#59).
- Hyperedge data model + subset-repetition statistics (#62).
- `compute_hyperedge_features()` engine (#63).
- Hyperedge simulator for undirected meetings (#64).
