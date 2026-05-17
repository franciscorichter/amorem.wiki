# Endogenous catalogue

`amore` exposes 68 endogenous statistics organised into six
families and seven variant axes. The simulator and the post-hoc
`compute_endogenous_features()` engine cover the catalogue
together: every shared statistic is parity-tested row-for-row on
common event logs. The 12 newest variants — `count_interrupted`,
`binary_interrupted`, `exp_decay_interrupted` for transitivity,
cyclic, sending balance, and receiving balance — are post-hoc
only at the moment; simulator-side generation is a roadmap item.

## Families

| Family | Captures |
|---|---|
| Per-actor | Sender outdegree, receiver indegree, last-event recency |
| Reciprocity | Has the receiver previously fired toward the sender? |
| Transitivity | Closure of two-paths $s \to k \to r$ |
| Cyclic | Closure of cycles $s \to r \to \ldots \to s$ |
| Sending balance | Joint sending behaviour of sender vs alters |
| Receiving balance | Joint receiving behaviour of receiver vs alters |

## Variant axes

- `count` — number of historical realisations.
- `binary` — indicator of ≥ 1 historical realisation.
- `exp_decay` — exponential decay (`half_life` required).
- `time_recent` — elapsed time since the most recent realisation.
- `time_first` — elapsed time since the first realisation.
- `ordered` — variant restricted to ordered direction (transitivity / cyclic / sending balance / receiving balance).
- `interrupted` — resets to baseline once the relevant closure
  fires; the central methodological distinction of
  Juozaitienė & Wit (2024).

## Full name table

| Family | Statistic names |
|---|---|
| Per-actor | `sender_outdegree`, `receiver_indegree`, `recency` |
| Reciprocity | `reciprocity_binary`, `reciprocity_count`, `reciprocity_exp_decay`, `reciprocity_time_recent`, `reciprocity_time_first`, `reciprocity_binary_interrupted`, `reciprocity_count_interrupted`, `reciprocity_exp_decay_interrupted`, `reciprocity_time_recent_interrupted`, `reciprocity_time_first_interrupted` |
| Transitivity | `transitivity_binary`, `transitivity_count`, `transitivity_binary_ordered`, `transitivity_count_ordered`, `transitivity_exp_decay`, `transitivity_exp_decay_ordered`, `transitivity_time_recent`, `transitivity_time_first`, `transitivity_time_recent_ordered`, `transitivity_time_first_ordered`, `transitivity_time_recent_interrupted`, `transitivity_time_first_interrupted`, `transitivity_count_interrupted`†, `transitivity_binary_interrupted`†, `transitivity_exp_decay_interrupted`† |
| Cyclic | `cyclic_binary`, `cyclic_count`, `cyclic_binary_ordered`, `cyclic_count_ordered`, `cyclic_exp_decay`, `cyclic_exp_decay_ordered`, `cyclic_time_recent`, `cyclic_time_first`, `cyclic_time_recent_ordered`, `cyclic_time_first_ordered`, `cyclic_time_recent_interrupted`, `cyclic_time_first_interrupted`, `cyclic_count_interrupted`†, `cyclic_binary_interrupted`†, `cyclic_exp_decay_interrupted`† |
| Sending balance | `sending_balance_binary`, `sending_balance_count`, `sending_balance_binary_ordered`, `sending_balance_count_ordered`, `sending_balance_exp_decay`, `sending_balance_exp_decay_ordered`, `sending_balance_time_recent`, `sending_balance_time_first`, `sending_balance_time_recent_ordered`, `sending_balance_time_first_ordered`, `sending_balance_time_recent_interrupted`, `sending_balance_time_first_interrupted`, `sending_balance_count_interrupted`†, `sending_balance_binary_interrupted`†, `sending_balance_exp_decay_interrupted`† |
| Receiving balance | `receiving_balance_binary`, `receiving_balance_count`, `receiving_balance_binary_ordered`, `receiving_balance_count_ordered`, `receiving_balance_exp_decay`, `receiving_balance_exp_decay_ordered`, `receiving_balance_time_recent`, `receiving_balance_time_first`, `receiving_balance_time_recent_ordered`, `receiving_balance_time_first_ordered`, `receiving_balance_time_recent_interrupted`, `receiving_balance_time_first_interrupted`, `receiving_balance_count_interrupted`†, `receiving_balance_binary_interrupted`†, `receiving_balance_exp_decay_interrupted`† |

† Post-hoc only at the moment; the simulator's inner loop does not
yet generate from these variants (see
[Limitations and roadmap](Limitations-and-roadmap)).

## Bipartite support

The simulator's closure-family state matrices are sized
$|U| \times |U|$ over the unified actor universe;
`compute_endogenous_features()` is universe-agnostic via its
string-keyed history. Both paths handle bipartite and arbitrarily
overlapping sender / receiver sets for every closure-family
statistic and are cross-validated on bipartite seeds by the
parity test suite.

## C++ inner loop

`compute_endogenous_features()` dispatches automatically to a C++
implementation when every requested statistic is in the supported
subset: all count and binary closure variants, the three per-actor
statistics, and `recency`. The fast path is roughly 100× faster
than pure R on the Manufacturing dataset; timing, exp-decay,
ordered, and interrupted variants still take the pure-R path.

```r
amore::cpp_supported_stats()
```

returns the supported subset programmatically.
