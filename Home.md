# amore

An R package for the end-to-end relational event modelling workflow:
simulation, case–control sampling, endogenous feature engineering,
model selection, and inference.

`amore` implements a Gillespie-style event simulator with composable
exogenous, endogenous, and time-varying global covariates, and
exposes a single **41-statistic endogenous catalogue** — spanning
the full continuous / ordered / exp-decay / interrupted family
from [Juozaitienė & Wit (2024, JRSS-A)](https://doi.org/10.1093/jrsssa/qnae132)
— through both the simulator's inner loop and a parallel post-hoc
feature engine. Every shared statistic is cross-validated row-by-row
by a dedicated parity suite. The package ships three real-world REM
datasets directly (Classroom, Social Evolution, Manufacturing), so
the documented workflows run on real data out of the box.

## Wiki pages

1. **[Quick start](Quick-start)** — install and a 10-line worked
   example.
2. **[Simulation](Simulation)** — the five simulator modes, from
   minimal Gillespie to time-varying global covariates and the
   τ-leap approximation.
3. **[Endogenous catalogue](Endogenous-catalogue)** — the 41-stat
   table, families, and variant axes (count / binary / exp-decay /
   timing / interrupted / ordered).
4. **[Estimation](Estimation)** — case–control sampling, the
   no-intercept binomial-GLM / stratified Cox recipe, and the
   `compare_models()` helper.
5. **[Validation experiments](Validation-experiments)** — five
   end-to-end correctness experiments (linear recovery, smooth
   recovery, time-varying global, composition, scaling benchmark).
6. **[Datasets](Datasets)** — the three bundled REM datasets and
   their provenance.
7. **[Real-data analysis](Real-data-analysis)** — continuous vs
   interrupted timing, actor random effects, and smooth effect
   curves.
8. **[Limitations and roadmap](Limitations-and-roadmap)** —
   what works, what is open, and what is next.

## At a glance

- One-call simulator: `simulate_relational_events()`.
- Post-hoc feature engine: `compute_endogenous_features()`, with
  C++ inner loop for count / binary / per-actor statistics.
- Model comparison: `compare_models()` with AIC; single-axis
  actor random effects via Gamma frailty.
- Tested on every shipped dataset; ≥ 2300 unit tests, including a
  brute-force parity suite between the simulator and the post-hoc
  engine.

## Reference

Juozaitienė R., Wit E.C. (2024). *It's about time: revisiting
reciprocity and triadicity in relational event analysis*. Journal
of the Royal Statistical Society, Series A 188(4), 1246–1262.
