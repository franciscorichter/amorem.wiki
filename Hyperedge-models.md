# Hyperedge models

`amore` supports **relational hyper event models** (RHEMs) — the
extension of REMs from dyadic `(sender, receiver, time)` events to
set-valued `(I, J, time)` hyperedges, where `I` is a set of senders
and `J` is a set of receivers. Following
[Boschi, Lerner & Wit (2025)](https://arxiv.org/abs/2509.05289),
this lets a single event involve multiple actors per axis — e.g.
a paper authored by a co-author set citing a set of references, or
a multi-actor meeting (`J = ∅`).

## Data model

```r
hl <- hyperedge_log(
  I    = list(c("alice", "bob"),  c("alice", "carol"), c("bob", "carol")),
  J    = list(c("paperA"),         c("paperA", "paperB"), c("paperB")),
  time = c(1.0, 2.5, 4.0))

is_hyperedge_log(hl)        # TRUE
hyperedge_sizes(hl)         # adds size_I, size_J integer columns
```

| Function | Purpose |
|---|---|
| `hyperedge_log(I, J, time)` | Validating constructor; sorts by time |
| `is_hyperedge_log(x)` | Structural predicate |
| `as_hyperedge_log(event_log)` | Promote a dyadic log; each sender/receiver becomes a singleton |
| `as_dyadic_log(h)` | Inverse — succeeds only when `|I|=|J|=1` everywhere |
| `hyperedge_sizes(h)` | Adds `size_I` and `size_J` columns |

For undirected hyperevents (e.g. multi-actor meetings), pass
`J = list(character(0), ...)` and ignore the receiver-side
machinery downstream.

## Subset repetition

The canonical hyperedge-native covariate from the paper (eq. 4):

```r
hyperedge_activity(hl, I = c("alice","bob"), J = "paperA", t = 5)
# count of past events with {alice, bob} ⊆ I_m AND {paperA} ⊆ J_m

hyperedge_subrep(hl, I = c("alice","bob","carol"), J = "paperA",
                 t = 5, rho = 2, l = 1)
# average activity over every 2-subset of senders × 1-subset of
# receivers (paper eq. 4)
```

For dyadic events with `|I| = |J| = 1`, `hyperedge_subrep(rho=1, l=1)`
reduces to the standard dyad event count.

## Feature engine

`compute_hyperedge_features()` is the hyperedge analogue of
`compute_endogenous_features()`:

```r
feat <- compute_hyperedge_features(hl,
  stats = c("activity", "subrep_1_1", "subrep_2_1"))
```

| Stat name | Meaning |
|---|---|
| `"activity"` | `hyperedge_activity` on each row's `(I, J)` |
| `"subrep_<rho>_<l>"` | directed subset repetition |
| `"subrep_<rho>"` | undirected subset repetition (`l = 0`) |
| any name in the 68-stat catalogue | delegated to `compute_endogenous_features()` after `as_dyadic_log()` — requires every row to be dyadic |

## Simulator

For undirected multi-actor meetings (paper's Section 4 simulation
setup):

```r
hl <- simulate_hyperedge_events(
  n_events = 100,
  actors   = LETTERS[1:5],
  max_size = 3,
  baseline_rate = 0.2,
  endogenous_stats   = c("subrep_2", "size"),
  endogenous_effects = c(subrep_2 = 0.5, size = -0.3))
```

The simulator enumerates every subset of `actors` of size
`min_size..max_size`, scores each via the rolling event history,
draws an event proportional to its exp-score, and waits an
exponential time with rate equal to the total score. Output: a
`hyperedge_log()` with empty receiver sets (undirected).

Per-event cost is `O(sum_{s=1..w} C(|V|, s))` due to subset
enumeration — practical for `|V| <= 20` with `max_size <= 4`.

## Smooth effects on hyperedge data

Once features are computed, you can fit linear / TVE / NLE / TVNLE
specifications via `compare_models_smooth()` — see
[Estimation](Estimation). The case–control likelihood used by
`compare_models_smooth()` matches Boschi et al. (2025) equation 8.

## Two-mode directed simulator

For citation-style data (Boschi et al. 2025 Section 5), the
package also ships a two-mode directed simulator with separate
sender / receiver universes:

```r
hl <- simulate_directed_hyperedge_events(
  n_events  = 50,
  senders   = paste0("author", 1:5),
  receivers = paste0("paper",  1:5),
  max_size_I = 2, max_size_J = 2,
  baseline_rate = 0.3,
  endogenous_stats   = c("subrep_1_1", "size_I"),
  endogenous_effects = c(subrep_1_1 = 0.8, size_I = -0.4))
```

Supported endogenous stats: `"size_I"`, `"size_J"`, `"activity"`,
`"subrep_<rho>_<l>"`. Output is a `hyperedge_log()` with non-empty
`I` and `J` on every row.
