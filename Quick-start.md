# Quick start

## Install

From GitHub:

```r
# install.packages("remotes")
remotes::install_github("franciscorichter/amore")
```

The package depends on `survival` (for `coxph` / `clogit`) and
optionally `mgcv` (for smooth-effect curves on real data).

## A 10-line tour

```r
library(amore)

# 1. Simulate a one-mode network with one endogenous mechanism
cc <- simulate_relational_events(
  n_events           = 1200,
  senders            = paste0("a", 1:20),
  receivers          = paste0("a", 1:20),
  baseline_rate      = 1,
  n_controls         = 1,
  endogenous_stats   = "reciprocity_count",
  endogenous_effects = c(reciprocity_count = 0.6))

# 2. Recover beta from case-control output
survival::clogit(
  event ~ reciprocity_count + strata(stratum), data = cc)
```

## Two minutes on real data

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
  n_controls     = 3,
  random_effects = "sender",
  seed           = 11)
```

This returns an AIC table; with sender frailty on the Classroom
dataset, the continuous-timing specification wins — matching
Table 3 of Juozaitienė & Wit (2024). See
[Real-data analysis](Real-data-analysis) for the full discussion.

## Next steps

- [Simulation](Simulation) covers all five simulator modes.
- [Endogenous catalogue](Endogenous-catalogue) lists every
  statistic name accepted by both the simulator and the post-hoc
  engine.
- [Estimation](Estimation) explains the case–control recipe and
  the `compare_models()` helper.
