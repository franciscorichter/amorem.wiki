# Estimation

## Case–control sampling

The partial-likelihood for a relational event model factors over
events, with each factor a ratio between the firing dyad's rate
and the sum of rates over the risk set at that moment. The
*case–control* approximation replaces the full risk set sum with
an unbiased Horvitz–Thompson estimate that uses `n_controls`
sampled non-firing dyads per case:

```r
cc <- sample_non_events(event_log,
                         n_controls = 1,
                         scope = "all",
                         mode = "one")
```

`scope` selects which non-firing dyads form the candidate pool
(`"all"`, `"appearance"`, or `"citation"`); `mode` selects the
sampling design (`"one"` matched-set or `"two"` permuted).

## The no-intercept binomial-GLM recipe

For `n_controls = 1` the estimator is a no-intercept binomial GLM
on case-minus-control differences, which is asymptotically
equivalent to the case–control partial likelihood for matched
1:1 designs:

```r
feat <- compute_endogenous_features(cc,
  stats = c("reciprocity_count", "transitivity_count"))
# ... build differences, fit glm(family = "binomial", offset = 0, ...).
```

For `n_controls > 1` the estimator is a stratified Cox model via
`survival::coxph`, which is exactly `survival::clogit`'s internal
machinery. The stratum is the matched set; AIC values are
comparable across specifications that share a case–control draw.

## `compare_models()`

A single call evaluates a list of candidate specifications on the
same case–control sample and returns a tidy AIC table:

```r
data(classroom_events)
compare_models(
  classroom_events,
  models = list(
    count       = c("reciprocity_count", "transitivity_count"),
    continuous  = c("reciprocity_time_recent",
                    "transitivity_time_recent"),
    interrupted = c("reciprocity_time_recent_interrupted",
                    "transitivity_time_recent_interrupted")),
  n_controls = 3,
  seed       = 11)
```

| Argument | Meaning |
|---|---|
| `event_log` | data frame with `sender`, `receiver`, `time` |
| `models` | named list of character vectors of stat names |
| `n_controls` | controls per case (`1`: GLM; `>1`: stratified Cox) |
| `scope`, `mode` | passed to `sample_non_events()` |
| `random_effects` | `"sender"` or `"receiver"` — see below |
| `half_life` | required when any spec uses an exp-decay stat |
| `seed` | for the shared case–control draw |

Returned columns: `model`, `n_terms`, `n_obs`, `log_lik`, `AIC`,
`delta_AIC`; the winning spec has `delta_AIC = 0`. Rows are
sorted by AIC.

## Actor random effects

`compare_models()` accepts `random_effects = "sender"` or
`"receiver"` (requires `n_controls > 1`). Internally this injects
a Gamma `survival::frailty()` term on the requested actor axis
into the stratified Cox fit, matching the convention in
Juozaitienė & Wit (2024).

Without an actor-heterogeneity correction the count statistics
absorb sender/receiver activity differences themselves, so a
specification that should encode *"how recently did this dyad
fire?"* reduces to *"how active is this sender?"*. The frailty
term restores the intended interpretation; on Classroom it
flips the AIC ranking from count-best to continuous-best, recovering
Table 3 of the paper. See [Real-data analysis](Real-data-analysis)
for the numbers.

Two-axis frailty (`random_effects = c("sender", "receiver")`) is
supported via `coxme::coxme`, which avoids `survival::coxph`'s
one-sparse-term cap and the dense-penalty segfault. Two-axis fits
take noticeably longer than single-axis (one `coxme` fit per spec
typically runs in seconds to a minute on Classroom-sized data); use
when the model selection requires the full Juozaitienė & Wit
(2024) actor-heterogeneity correction. Requires the `coxme`
package (Suggests).

## `compare_models_smooth()`: TVE / NLE / TVNLE effects

Where `compare_models()` fits a *single* coefficient per statistic,
`compare_models_smooth()` lets each statistic take one of four
effect types: `linear`, `tve` (time-varying), `nle` (non-linear
in the covariate), or `tvnle` (jointly time-varying non-linear via
a tensor product smooth). Implementation follows
[Boschi, Lerner & Wit (2025)](https://arxiv.org/abs/2509.05289)
Section 3.3:

```r
compare_models_smooth(
  classroom_events,
  models = list(
    linear = c(reciprocity_count        = "linear",
               transitivity_count       = "linear"),
    nle    = c(reciprocity_time_recent  = "nle",
               transitivity_time_recent = "nle"),
    tve    = c(reciprocity_time_recent  = "tve",
               transitivity_time_recent = "tve"),
    tvnle  = c(reciprocity_time_recent  = "tvnle",
               transitivity_time_recent = "tvnle")),
  seed = 11, k = 5)
```

Internally each non-linear spec builds an `mgcv::gam` formula with
the case-vs-control matrix trick:

- `linear` — single column `d_stat = case - control`.
- `tve`    — `s(.time, by = d_stat)` — smooth in time × difference.
- `nle`    — `s(stat_mat, by = I_mat)` where `stat_mat = cbind(case, control)` and `I_mat = cbind(1, -1)`.
- `tvnle`  — `te(time_mat, stat_mat, by = I_mat)` tensor product smooth.

The model is fit by `mgcv::gam(method = "REML")` with the
degenerate logistic likelihood from Boschi et al. equation 8. AIC
values are directly comparable across specs because every fit
shares the same case-control sample.

## `compare_models_global()`: global covariate effects

A *global* covariate varies in time but is constant across all
interacting pairs at any given instant — temperature, time-of-day,
the residual baseline hazard `g_0(t)`. Standard case-control
partial likelihood structurally cannot identify a global effect
because it cancels in the focal-vs-control rate ratio (both pairs
are evaluated at the same time). The fix of
[Lembo, Juozaitienė, Vinciotti & Wit (2025)](https://doi.org/10.1093/jrsssc/qlaf058)
is a random per-dyad time shift `H_sr ~ Exp(rate)`, so the focal
event and the sampled non-event are evaluated at *different* times.
With one non-event per event the partial likelihood collapses to a
degenerate logistic GAM that `mgcv` fits directly:

```r
g <- data.frame(time        = seq(0, max(classroom_events$time), length = 50),
                temperature = sin(seq(0, 2 * pi, length = 50)))
compare_models_global(
  classroom_events,
  models = list(
    dyadic_only = c(reciprocity_count = "linear",
                    transitivity_count = "linear"),
    with_global = c(reciprocity_count = "linear",
                    temperature       = "global_smooth")),
  global_covariates = g, seed = 11, k = 5)
```

Three new effect types reference `global_covariates`:

| Effect type | Smooth | Use |
|---|---|---|
| `global_smooth` | `s(x_global)` | generic global covariate |
| `global_cyclic` | `s(x_global, bs = "cc")` | periodic axes (time-of-day) |
| `global_time`   | smooth on time itself | recovers residual `g_0(t)` |

Existing effect types (`linear`, `nle`, `tve`, `tvnle`) still work
on dyadic / node-level stats in the same `models` list, and AIC
values are directly comparable across all specs because the
case-control table is reused.

`shift_scale` (default `1`) multiplies the mean inter-event time
used to set the exponential rate of `H_sr`. Larger values widen
the shifts and improve identifiability of slow global signals at
the cost of bias under fast-varying `g_0`. The `global_time` spec
can produce a degenerate fit on small / uninformative data — when
this happens the result is `NA` rather than a hard error.

### Recency preprocessing

`transform_recency(delta, half_life = NULL, reference = NULL)`
maps non-negative inter-event time gaps to bounded weights via
`exp(-delta / (2 * m))`, with `m` the median of the supplied (or
reference) gaps. The default median rule sends zero → 1 and the
median gap → exp(−1/2) ≈ 0.607; an explicit `half_life` overrides
this. Useful as a preprocessing step for global / exogenous
covariates fed into `compare_models_global()`.

## Beyond AIC: coefficient inspection

`compare_models()` reports summary statistics. To inspect the
coefficients of one chosen specification, draw the case–control
sample once and fit `survival::coxph` or `glm` directly. For
smooth functions of timing statistics, prefer
`compare_models_smooth()` (above) — it sets up the matrix design
correctly and exposes the four effect types through a single API.
For pre-existing `coxph(pspline(...))` workflows, the Manufacturing
smooth-effect curves in
[Real-data analysis](Real-data-analysis) show the equivalent.

## Goodness-of-fit: cumulative martingale residual tests

`amore` implements the four GOF tests of
[Boschi & Wit (2025)](https://doi.org/10.1007/s11222-025-10751-2)
on the cumulative martingale residual process `G[γ̂, u]`. After
normalisation, `Ŵ[γ̂, u] = Ĵ^{-1/2} · n^{-1/2} · G[γ̂, u]` converges
to a standard (multivariate) Brownian bridge under correct
specification.

```r
m <- c(reciprocity_count  = "linear",
       transitivity_count = "linear")

# Per-covariate FLE test (Kolmogorov-Smirnov p-value, closed form).
gof_univariate(classroom_events, m, "reciprocity_count", seed = 11)

# Omnibus test across all covariates (Cauchy combination, eq. 19).
gof_global(classroom_events, m, seed = 11)

# Multivariate test for a smooth/RE covariate (BB-simulated p-value).
gof_multivariate(classroom_events,
  model = c(reciprocity_count = "linear"),
  covariate = "reciprocity_time_recent",
  k_basis = 5, n_sim = 1000, seed = 11)

# Test an auxiliary statistic not in the model formulation.
gof_auxiliary(classroom_events,
  model = c(reciprocity_count = "linear"),
  auxiliary = "transitivity_count", n_sim = 1000, seed = 11)
```

| Function | Statistic | p-value computation |
|---|---|---|
| `gof_univariate` | `T_x = sup_u \|Ŵ[u]\|` | exact KS series (eq. 15) |
| `gof_multivariate` | `T_ψ = sup_u \|\|Ŵ[u]\|\|²` | `n_sim` simulated q-dim Brownian bridges |
| `gof_global` | `T_o = mean tan(π(½−P_l))` | `½ − arctan(T_o)/π` (Liu & Xie 2020) |
| `gof_auxiliary` | `T_φ = sup_u \|G[u]\|/√n` | `n_sim` standard-normal multipliers |

These tests are complementary to the AIC-based selection performed by
`compare_models*()`: AIC ranks competing fits, GOF tests check that
the ranked-best fit is actually adequate. Rejecting the global test
warrants inspecting the per-component tests to localise the
misspecification.

## Goodness-of-fit: martingale residuals (pointwise)

`martingale_residuals(event_log, model, ...)` returns per-observation
residuals from a one-control-per-case partial-likelihood fit:

```r
res <- martingale_residuals(
  classroom_events,
  model = c(reciprocity_count  = "linear",
            transitivity_count = "linear"),
  seed = 7)
plot(res$time, res$residual,
     col = ifelse(res$role == "case", "red", "grey60"),
     ylab = "Martingale residual", xlab = "Event time")
abline(h = 0)
```

The residual is `M_i = y_i - π_i` where `π_i = exp(η_i) / (exp(η_case) + exp(η_ctrl))`
is the fitted probability that observation `i` is the case in its
two-element risk set. Residuals sum to zero within each stratum by
construction; deviations from the null pattern when plotted against
time or a covariate signal model miscalibration. Currently supports
linear-effect specs only.
