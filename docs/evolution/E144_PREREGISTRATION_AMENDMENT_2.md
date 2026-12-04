# CAIN-42 E144 — Preregistration Amendment 2 (O6: mathematical law discovery)

**FIRME AI CORPORATION · CAIN-42 · E144 · written 2026-11-22, before any O6 data exists.**
AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · neural weights modified: NO · model calls: 0 · paid API: $0.00.

Amendment to `docs/evolution/E144_PREREGISTRATION.md` and `E144_PREREGISTRATION_AMENDMENT_1.md`. The confirmatory
H1–H3 family is unchanged. O6 is an **exploratory** study, registered before its rows existed, and does not enter the
Holm-corrected family. Its purpose is to test discovery in a second discipline (symbolic mathematics), so E144
does not present one causal domain as "multi-discipline discovery".

## O6 — recovering a hidden mathematical law from chosen evaluations

*Question.* Can the organism recover an unknown quadratic law over a finite field from its own evaluation queries,
falsify a wrong candidate, and predict held-out evaluations better than a no-learning prior and a random-query fit?

*Design.* 12 sealed instances. Hidden law `f(x) = (a·x² + b·x + c) mod 17` with `a,b,c` drawn by the study RNG
(the solver never reads them). One evaluation costs one query. Arms:

| arm | queries | rule |
|---|---|---|
| `discovery` | active: x = 0,1,2; then random x while the fit is not unique (cap 6); then a **falsification pass** on 4 fresh x | claim only if exactly one `(a,b,c)` fits every observation after falsification |
| `random` | 6 uniformly random x (same cap), no active design, no falsification | choose the lexicographically first consistent `(a,b,c)`; an ambiguous fit is counted as a refusal |
| `prior` | one query (x = 0) | assume the constant law `(0,0,f(0))` |

Metric per instance: exact recovery of `(a,b,c)`; prediction accuracy on 20 held-out x values; learning queries used.
Unit = instance; 3 seeds → 36 paired units. A refused/ambiguous fit predicts the opposite of the truth on held-out
points (counted wrong), never a free pass.

*Preregistered outcome.* `discovery` − `random` exact recovery > 0 is the active-design claim; `discovery` − `prior`
held-out prediction > 0 with **+0.05** threshold is the learning claim. If active design ties random, that is reported
as a negative: for this law class, fitting from random samples is enough and active query selection adds nothing.

## Analysis and boundaries

Same statistics as O1–O5: paired mean, W/L/T (1e-12), one-sided exact sign test in log space, bootstrap 95 % CI
(10,000 resamples, seed 144), preregistered thresholds, `UNDERPOWERED` below 36 units. Raw per-instance rows are
kept. Constructed finite-field task; the same team wrote the law generator, solver and verifier; no model calls.
This is a second constructed domain, not a claim of general scientific intelligence.
