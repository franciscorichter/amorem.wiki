# Real-data analysis

The bundled datasets (see [Datasets](Datasets)) ship with three
reproducible analyses that mirror the headline findings of
Juozaitienė & Wit (2024).

## Reciprocity and transitivity coefficients

A no-intercept binomial-GAM fit on case-minus-control differences
recovers the signs and rough magnitudes of `reciprocity_count`,
`reciprocity_time_recent`, `transitivity_count`, and
`transitivity_time_recent` on Classroom and on the Manufacturing
30-day slice. Driver: `realdata_fit.R`.

## Continuous vs interrupted timing

A central methodological contribution of the paper is the
distinction between continuous and interrupted timing variants
(the interrupted variant resets to baseline as soon as the
relevant reciprocity / triadic cycle closes).

Both variants are exposed for every closure family; the headline
table compares the three minimal specifications:

- **count** — `*_count` variants of reciprocity and transitivity;
- **continuous** — `*_time_recent` variants (paper $r^{(4ac)} / t^{(7ac)}$);
- **interrupted** — `*_time_recent_interrupted` variants
  (paper $r^{(4ai)} / t^{(7ai)}$).

| Specification | Classroom AIC | Radoslaw 30d AIC |
|---|---:|---:|
| count | 615.0 | 6,631.2 |
| continuous | 846.2 | 14,547.6 |
| interrupted | 883.4 | 13,211.8 |

On the larger Radoslaw slice the interrupted variant beats the
continuous one by 1,336 AIC points, mirroring Table 3 of the
paper. A joint fit confirms that the continuous and interrupted
variants carry *distinct* information rather than redundant
signal: every coefficient is highly significant and the
interrupted estimates take the opposite sign of their continuous
counterparts. Driver: `realdata_interrupted_comparison.R`.

## Actor random effects

Without an actor-heterogeneity correction the count statistic
absorbs sender/receiver activity differences and tops the AIC
table; the headline ordering of the paper only emerges once a
Gamma frailty is included.

`compare_models()` exposes a `random_effects` argument that
injects a Gamma `survival::frailty()` term on the requested
actor axis into the stratified Cox fit. Re-running the Classroom
three-way comparison with `random_effects = "sender"` (and
`n_controls = 3`) reverses the ranking:

| Specification | AIC, no RE | AIC, sender RE | Δ |
|---|---:|---:|---:|
| count | 11,880.5 | — *(failed to converge)* | — |
| continuous | 12,120.2 | **11,776.8** | −343.4 |
| interrupted | 12,283.6 | 11,960.5 | −323.2 |

The count specification fails the inner Newton–Raphson update of
`coxpenal.fit` once sender heterogeneity is absorbed and is
reported as `NA`; the continuous variant becomes the AIC-best by
184 points over the interrupted variant. Driver:
`exp_random_effects.R`.

Two-axis frailty (sender *and* receiver simultaneously) is now
supported via `random_effects = c("sender", "receiver")`, which
dispatches to `coxme::coxme()`. On the same Classroom seed, the
two-axis fit produces a clean AIC table with all three specs
converging — the count path that failed under single-axis sender
frailty now fits, and the AIC values are noticeably lower across
the board because the second random term absorbs additional actor
heterogeneity:

| Specification | AIC, two-axis RE |
|---|---:|
| count | **11,038.2** |
| continuous | 11,268.2 |
| interrupted | 11,531.1 |

## Smooth effect curves

Replicating Figure 6 of the paper: a stratified Cox model with
`pspline(stat, df = 4)` smooths on four endogenous statistics
(reciprocity time-recent, transitivity time-recent, and their
interrupted variants), fit on the Manufacturing 30-day slice with
three controls per case. The fitted partial-effect curves
reproduce the qualitative shape of the paper's Figure 6: the
continuous-time variants are nearly monotone, while the
interrupted-time variants show the characteristic non-monotone
shape of cycle-closure-resettable effects.

Driver: `figures_smooth_effects.R`.
