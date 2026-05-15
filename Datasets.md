# Bundled datasets

`amore` ships three real-world REM datasets directly, both as
tidy event tables loadable via `data(...)` and as their original
raw sources accessible from `system.file("extdata", ...)`. The
fourth dataset analysed by Juozaitienė & Wit (2024) — Enron — is
intentionally not bundled because the only publicly archived
version is an aggregated daily edge-weight table rather than the
event-level slice the paper analyses.

| Dataset | Event table | Events | Actors | Source |
|---|---|---:|---:|---|
| Classroom | `classroom_events` | 691 | 20 | McFarland (2001) |
| Social Evolution | `social_evolution_calls` | 439 | 54 | Madan et al. (2011) |
| Manufacturing | `radoslaw_email` | 82,927 | 167 | Michalski et al. (2014) / Network Repository |

## Provenance

- **Classroom** comes from the `networkDynamic` CRAN package.
- **Social Evolution** comes from the `goldfish` GitHub package.
- **Manufacturing** comes from Network Repository as the
  `ia-radoslaw-email` dataset.

## Time conventions

Times are normalised to:

- **minutes** (Classroom), and
- **days since the first event** (Social Evolution, Manufacturing).

The original Unix-epoch timestamps are preserved as a
`unix_origin` attribute on each event frame:

```r
data(radoslaw_email)
attr(radoslaw_email, "unix_origin")
```

## Auxiliary objects

- `dist_matrix` — a $56 \times 56$ matrix of inter-state
  geographic distances, used by Experiment 2 in
  [Validation experiments](Validation-experiments).
- `state_codes` — the row/column labels of `dist_matrix`.

## Citing the datasets

If you publish results from any bundled dataset, please cite the
original source in addition to citing `amore`:

- McFarland, D.A. (2001). *Student resistance: How the formal and
  informal organization of classrooms facilitate everyday forms
  of student defiance.* American Journal of Sociology.
- Madan, A. et al. (2011). *Sensing the "health state" of a
  community.* IEEE Pervasive Computing.
- Michalski, R. et al. (2014). *Matching organizational structure
  and social network extracted from email communication.*
- Juozaitienė R., Wit E.C. (2024). *It's about time: revisiting
  reciprocity and triadicity in relational event analysis.*
  JRSS-A 188(4), 1246–1262.
