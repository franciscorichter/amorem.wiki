# Limitations and roadmap

## What the package does well today

- Composable simulation across the three covariate families with
  correct boundary-aware semantics for time-varying globals.
- An exact-Gillespie inner loop *plus* a τ-leap approximation
  for high-rate regimes (see [Validation experiments](Validation-experiments)).
- The 41-stat endogenous catalogue ([Endogenous catalogue](Endogenous-catalogue)),
  exposed identically by the simulator and the post-hoc engine and
  guarded by a brute-force-validated cross-implementation parity
  suite.
- Three real-world REM datasets bundled directly with the package
  ([Datasets](Datasets)).

## Honest limitations

### Bipartite closure stats are supported but novel

Both the simulator and the post-hoc engine handle bipartite and
arbitrarily overlapping sender / receiver sets for every
closure-family statistic. Best-practice modelling conventions for
bipartite REMs are less standardised than for one-mode networks;
users should verify that the statistic they request is meaningful
in their domain.

### Remaining catalogue gaps

The interrupted *count*, *binary*, and *exp-decay* variants of
the triadic closure family (paper $t^{(1i)} \ldots t^{(8bii)}$ in
their entirety) are not yet supported. The ordered variants of
the cyclic, sending-balance, and receiving-balance families are
available in the *post-hoc* engine
(`compute_endogenous_features()`) but the simulator inner loop
only generates the transitivity-ordered variant; generative
support for the other three families is a roadmap item. The
timing variants of those remaining specifications are the ones
empirically selected by Table 3 of the paper and they are already
in place.

### No global-effect inference

Because the global multiplier cancels in the partial-likelihood
ratio, $\beta_g$ is not identifiable from case–control output
alone. Full-likelihood inference (or auxiliary information such
as the realised time grid) is required and is not yet provided.

### Single-axis actor random effects only

`compare_models()` accepts `random_effects = "sender"` or
`"receiver"`, injecting a Gamma `survival::frailty()` term into
the stratified Cox fit; see [Real-data analysis](Real-data-analysis)
for the AIC reversal this enables on Classroom. Two-axis frailty
(sender *and* receiver simultaneously) is blocked by
`survival::coxph`'s one-sparse-term cap and the dense-penalty
path's numerical instability on small data; a `coxme`- or
`mgcv`-backed dispatch is left for a future release.

### No native time-varying *dyadic* covariates

The global covariate API is piecewise constant in time and shared
across dyads. Dyad-time grids (e.g. dyad-specific seasonality)
would require an extended API.

### C++ inner loop is partial

The post-hoc `compute_endogenous_features()` was the practical
bottleneck (89 s on the full Manufacturing dataset with ten
statistics, in pure R). An Rcpp inner loop now covers every count
/ binary / per-actor statistic plus `recency`, dropping the same
workload to under one second; the wrapper dispatches
automatically when every requested statistic is in the supported
subset. Timing, exp-decay, ordered, and interrupted variants
still take the pure-R path and remain a roadmap item.

## Near-term roadmap

1. Simulator-side support for the ordered cyclic / sending-balance /
   receiving-balance variants (post-hoc support already landed);
   the remaining gaps from Table 3 of Juozaitienė & Wit (2024)
   (full interrupted count / binary / exp-decay families for the
   triadic closure stats).
2. A full-likelihood path for $\beta_g$.
3. A dyad-time-grid covariate API.
4. C++ coverage for the timing / exp-decay / ordered / interrupted
   variants.
5. Two-axis actor random effects via `coxme::coxme` or
   `mgcv::gam`.
