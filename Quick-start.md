# Quick start

This page is an end-to-end demo of `amore`'s two flagship workflows
in **under one minute of wall time**: simulating a relational event
stream and then recovering its driving coefficient, and ranking
candidate model specifications on a real dataset with AIC.

Every code block here is run on every release; numbers and plots
below are the actual output (not stylised examples).

## Install

From GitHub:

```r
# install.packages("remotes")
remotes::install_github("franciscorichter/amore")
```

Hard dependencies: `Rcpp`, `survival` (for `coxph` / `clogit`),
`mgcv` (for smooth-effect curves). Suggested: `coxme` (two-axis
random effects).

## 1. Simulate, then recover

A 20-actor network, 1200 events, with a single endogenous mechanism
— *reciprocity* at strength `β = 0.6`:

```r
library(amore)
suppressPackageStartupMessages(library(survival))

set.seed(1)
cc <- simulate_relational_events(
  n_events           = 1200,
  senders            = paste0("a", 1:20),
  receivers          = paste0("a", 1:20),
  baseline_rate      = 1,
  n_controls         = 1,                 # one matched non-event per event
  endogenous_stats   = "reciprocity_count",
  endogenous_effects = c(reciprocity_count = 0.6))

fit <- clogit(event ~ reciprocity_count + strata(stratum), data = cc)
coef(fit)
#> reciprocity_count 
#>             0.542
confint(fit)
#>                       2.5 %    97.5 %
#> reciprocity_count    0.349     0.734
```

The 95% interval `(0.35, 0.73)` covers the true coefficient `0.6`.
The simulator emits a **case-control table** directly (with one
sampled non-event per event when `n_controls = 1`), so the
recovery step is a single `clogit` call.

![Cumulative events over simulation time](figures/quickstart-timeline.png)

## 2. Two minutes on real data

`amore` ships three real-world REM datasets. The simplest workflow
is `compare_models()` — draw one case-control sample, fit a list of
candidate specifications on it, return a tidy AIC table:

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
  n_controls = 1, seed = 11)
#>         model n_terms n_obs   log_lik      AIC delta_AIC
#> 1       count       2   691 -305.5233 615.0466     0.000
#> 2  continuous       2   691 -421.1231 846.2462   231.200
#> 3 interrupted       2   691 -439.6904 883.3809   268.334
```

![AIC ranking, Classroom, no random effects](figures/quickstart-aic.png)

Runtime: **~20 s** on a 2021 M1 Max. Without actor random effects
the **count** specification wins by a huge margin (ΔAIC ≈ 231 vs
the next best). This ranking is, however, *misleading* — count
statistics absorb sender activity heterogeneity, so a model that
should encode "how recently did this dyad fire?" reduces to "how
active is this sender?" Adding a sender frailty term

```r
compare_models(..., n_controls = 3, random_effects = "sender")
```

flips the ranking, with **continuous** timing winning by ΔAIC ≈ 6
— matching Table 3 of Juozaitienė & Wit (2024). See
[Real-data analysis](Real-data-analysis) for the numbers and the
full discussion.

## Next steps

| Page | What it covers |
|---|---|
| [Simulation](Simulation) | The five dyadic simulator modes and the hyperedge simulator for multi-actor meetings |
| [Endogenous catalogue](Endogenous-catalogue) | The 68-stat dyadic table plus hyperedge-native subset repetition |
| [Estimation](Estimation) | Case-control sampling, linear/smooth/global-covariate model comparison, GOF tests |
| [Hyperedge models](Hyperedge-models) | RHEMs with set-valued sender/receiver hyperedges |
| [Real-data analysis](Real-data-analysis) | Classroom, Manufacturing, frailty, smooth effects |
| [Validation experiments](Validation-experiments) | Parity tests + MLE recovery + scaling |
| [Datasets](Datasets) | The three bundled REM datasets and their provenance |
