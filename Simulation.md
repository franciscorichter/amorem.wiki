# Simulation

`amore` exposes a single front-door simulator,
`simulate_relational_events()`, that composes five mechanisms on
top of a Gillespie-style event-by-event inner loop:

1. **Minimal Gillespie** — homogeneous baseline rate over all
   admissible dyads.
2. **Per-dyad contribution logits** — a static $S \times R$
   matrix of log-rate adjustments (e.g.\ inter-state distances,
   role similarities).
3. **Exogenous sender / receiver covariates** — per-actor
   numeric tables with their effect vectors.
4. **Endogenous statistics** — any subset of the 41 statistics
   listed in [Endogenous catalogue](Endogenous-catalogue), updated
   after each fired event.
5. **Time-varying global covariates** — piecewise-constant
   modifiers tied to an interval grid, advanced with a
   boundary-aware Gillespie scheme.

A τ-leap approximation is available via `method = "tau_leap"`; it
stabilises at roughly 30× faster than exact Gillespie by
n_actors = 100. See [Validation experiments](Validation-experiments)
for the scaling benchmark.

## Per-feature argument map

| Feature | Arguments | Notes |
|---|---|---|
| Dyad-level contribution | `contribution_logits` | $S \times R$ matrix of log-rate contributions |
| Static sender / receiver | `sender_covariates`, `sender_effects`, `receiver_covariates`, `receiver_effects` | per-actor tables; effects required |
| Endogenous | `endogenous_stats`, `endogenous_effects` | any of the 41 stats |
| Exp-decay half-life | `half_life` | required when any `*_exp_decay` stat is active |
| Time-varying global | `global_covariates`, `global_effects` | piecewise constant on `time_start` intervals |
| Case–control output | `n_controls` | ≥ 1 activates stratified output |
| Algorithm | `method`, `tau` | `"gillespie"` (exact) or `"tau_leap"` |
| Risk-set rule | `risk` | `"standard"` or `"remove"` |

## The minimal Gillespie path

```r
ev <- simulate_relational_events(
  n_events      = 500,
  senders       = LETTERS[1:6],
  receivers     = LETTERS[1:6],
  baseline_rate = 1)
```

## Endogenous structure

```r
ev <- simulate_relational_events(
  n_events           = 1000,
  senders            = letters[1:10],
  receivers          = letters[1:10],
  endogenous_stats   = c("reciprocity_count", "transitivity_count"),
  endogenous_effects = c(reciprocity_count = 0.4,
                          transitivity_count = 0.3))
```

## Case–control output

Set `n_controls = k` to emit a stratified case–control table
directly: each fired event becomes one *case* row paired with `k`
*control* rows drawn from the non-event risk set at that moment,
sharing a `stratum` id.

```r
cc <- simulate_relational_events(
  n_events           = 1200,
  senders            = paste0("a", 1:20),
  receivers          = paste0("a", 1:20),
  endogenous_stats   = "reciprocity_count",
  endogenous_effects = c(reciprocity_count = 0.6),
  n_controls         = 1)
```

## τ-leap approximation

```r
ev <- simulate_relational_events(
  n_events      = 50000,
  senders       = paste0("a", 1:100),
  receivers     = paste0("a", 1:100),
  baseline_rate = 1,
  method        = "tau_leap",
  tau           = 0.05)
```

The τ-leap path uses Poisson sampling on intervals of size τ; see
the benchmark in [Validation experiments](Validation-experiments)
for the scaling crossover with exact Gillespie.

## Time-varying global covariates

```r
g <- data.frame(time_start = c(0, 2, 5),
                weekend    = c(0, 1, 0))
ev <- simulate_relational_events(
  n_events          = 800,
  senders           = LETTERS[1:8],
  receivers         = LETTERS[1:8],
  baseline_rate     = 1,
  global_covariates = g,
  global_effects    = c(weekend = -1.5))
```

A boundary-aware Gillespie scheme advances the clock across each
`time_start` boundary without artificially recording or losing
events.
