# Validation experiments

Five end-to-end experiments stress different correctness properties
of the simulator and the estimation pipeline. Each follows the
same template: property tested (motivation), experimental design
(setup), package-side recipe, numerical outcome, and the
reproducibility driver script. All experiments use the master
seed `20260514`.

## Experiment 1 — recovery of a linear endogenous effect

A one-mode 20-actor network with `reciprocity_count` and
$\beta_{\text{true}} = 0.6$, 1,200 events per replicate, one
control per case, 200 Monte Carlo replicates.

**Result.** Mean estimate $0.615$ (bias $+0.015$, $2.5\%$ of
$\beta_{\text{true}}$); empirical SD $0.116$; mean reported SE
$0.115$ (calibrated); 95% Wald coverage $0.940$.

Drivers: `exp1_reciprocity.R` (single replicate),
`exp1_recovery_mc.R` (Monte Carlo + figure).

## Experiment 2 — recovery of a non-linear smooth effect

The bundled $56 \times 56$ `dist_matrix` of inter-state distances;
log-distance rescaled to $d_{sr}$; per-dyad contribution
$f(d) = \sin(-d / 1.5)$. 2,000 events, three controls per case,
mean-centered cubic-regression-spline smooth fitted inside a
stratified `clogit`.

**Result.** Centred RMSE 0.121; correlation 0.983 between the
estimated and true smooth. Driver: `exp2_distance.R`.

## Experiment 3 — time-varying global covariate

Tests that the boundary-aware Gillespie scheme advances across
interval boundaries without artificially recording or losing
events. Compares the empirical interval-event distribution
against the analytic Poisson expectations.

Driver: `exp3_weekday.R`.

## Experiment 4 — composition

All three covariate families active simultaneously; recovers a
known coefficient vector across exogenous and endogenous terms
on a single simulated dataset.

Driver: `exp4_composition.R`.

## Experiment 5 — scaling benchmark

A $5 \times 6 \times 2$ wall-clock sweep on a Mac Studio
(M1 Max, 64 GB):
- $n_{\text{actors}} \in \{10, 20, 40, 75, 100\}$
- $n_{\text{events}} \in \{500, 1{,}000, 2{,}500, 5{,}000, 10{,}000, 20{,}000\}$
- algorithm $\in \{\text{gillespie}, \text{tau\_leap}\}$

| $n_\text{actors}$ | $n_\text{events}$ | Gillespie (s) | τ-leap (s) |
|---:|---:|---:|---:|
| 10 | 500 | 0.007 | 0.301 ⁺ |
| 10 | 20,000 | 0.090 | 0.188 |
| 40 | 500 | 0.007 | 0.001 |
| 40 | 20,000 | 0.198 | 0.048 |
| 100 | 500 | 0.030 | 0.002 |
| 100 | 5,000 | 0.304 | 0.012 |
| 100 | 20,000 | 1.206 | 0.039 |

⁺ one-off JIT cold start; τ-leap stabilises at ~30× faster than
Gillespie by $n_\text{actors} = 100$.

The post-hoc `compute_endogenous_features()` engine has its own
C++ inner loop covering the count / binary / per-actor subset;
it drops the Manufacturing-scale workload from ~89 s in pure R
to under one second.

Driver: `benchmark.R` (run with `Rscript benchmark.R FULL` for
the full grid).
