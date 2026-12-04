# CAIN-42 E144 — Preregistration Amendment 1 (exploratory organism suite)

**FIRME AI CORPORATION · CAIN-42 · E144 · written 2026-11-22, before any O1–O5 data exists.**
AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · neural weights modified: NO · model calls: 0 · paid API: $0.00.

Amendment to `docs/evolution/E144_PREREGISTRATION.md`. The confirmatory H1–H3 analysis is unchanged and is
frozen by the stopping rule. This amendment registers **five exploratory studies** (O1–O5) that exercise the
architecture the main study does not: a unified predictive world model, capability transfer, research memory,
scientific discovery and a research collective.

**Status of these results: EXPLORATORY.** They are reported with the same raw rows, preregistered thresholds and
independent recomputation, but they do **not** enter the Holm-corrected confirmatory family. A PASS below is a
bounded, constructed-environment result; it is not evidence of AGI and does not by itself support an RSI claim.
The one RSI claim remains H2 (and H2b), per the original preregistration.

Environments are the ten constructed E142 world families and their levels. The E142 agent, world model and
transfer mechanism are reused unchanged; E144 adds the study design, the sealed evaluation and the records.

---

## O1 — unified world model: transfer, prediction and planning

*Question.* Does a world model that carries abstract rules from **source** families to **held-out target**
families predict target transitions and complete target goals better than learning from scratch, naive
index-based transfer, or a frequency baseline?

*Design.* Per seed: learn a rule prior by running the E142 agent for 400 steps on one instance from each of six
source families (levels 1,2,4,6,8,9). Targets: four families held out of the prior (the remaining four families),
levels 3,5,6,9, two instances each (8 targets per seed), generated with the study's salt. Arms, all at the same
400-step budget:

| arm | model |
|---|---|
| `aligned` | prior from source rules, feature/action correspondence from label signatures (`align_prior`) |
| `naive` | prior applied by raw index (no alignment) |
| `scratch` | no prior |
| `no_model` | no learned model; fixed round-robin action policy |

Metrics per target instance (evaluator computes from the exported model and the true dynamics): transition
prediction accuracy, goal completion over three starts, hazards per episode. Unit = target instance; 3 seeds.

*Preregistered outcome.* `aligned` − `scratch` prediction accuracy > 0 with a positive paired mean, and
`aligned` − `no_model` goal completion > 0. Threshold: **+0.03** prediction accuracy. Reported with a per-seed
sign test and bootstrap CI; no multiplicity claim (exploratory).

## O2 — capability transfer to unseen families

*Question.* Does a capability learned on source families (a strategy mix plus a rule prior) raise held-out score
on unseen families beyond from-scratch learning, retrieval-only reuse, compute-matched random exploration, and
an ablated world model?

*Design.* Same source/target split and salt as O1, two target instances per family × four families = 8, 3 seeds.
Arms: `capability` (best of eight strategy mixes on 8 source instances, plus aligned prior), `scratch`
(default mix, no prior), `retrieval` (reuse the source instance's exported rules verbatim as facts, no learning),
`random` (compute-matched: a different random action policy per instance at the same 400-step budget),
`no_world_model` (best mix, prior disabled and model updates disabled — planner falls back to round-robin).

*Preregistered outcome.* `capability` − `scratch` held-out score > 0 (positive paired mean). Threshold **+0.03**
score. `capability` must also be ≥ `retrieval` on the mean; if retrieval ties or wins, the result is reported as
"reuse, not acquisition".

## O3 — research memory and behavioural improvement

*Question.* Does remembering the outcomes of earlier self-improvement attempts change later research behaviour
for the better on held-out families, compared with no memory, reset memory and retrieval-only memory?

*Design.* E142 `rsi_ow.lineage` (2 generations, 3 candidates, 8 development instances) on four source families;
memory kinds `full` (outcome memory), `none`, `reset` (memory cleared each generation), `retrieval` (reuse the
last modification without its outcome). Each arm's final configuration is scored on 12 sealed held-out instances
from four different families (never used in the lineage). 3 seeds. Unit = sealed instance.

*Preregistered outcome.* `full` − `none` sealed score > 0 with a positive paired mean and **+0.02** threshold;
`full` − `retrieval` is reported descriptively (a memory that ignores outcomes is expected to be weaker).

## O4 — scientific discovery: causal rule recovery and falsification

*Question.* Can the organism recover the hidden boolean rules of an unfamiliar causal system from its own
interventions, and do the recovered rules predict held-out interventions better than the two strongest
alternatives?

*Design.* The E142 `switch` family: k switches, two lamps, each lamp a boolean function (`and`, `or`, `xor`,
`nand`) of two inputs. 12 sealed instances. The solver may toggle any switch and observe all outputs (cost 1
intervention). Arms: `discovery` (intervene on each input pair, fit the function from the truth table, then spend
remaining interventions on **falsification**: propose the fitted rule, find a counterexample if one exists, refit);
`random` (same number of random interventions, then the best frequency guess); `prior` (no interventions, guess
`and`). Metric: exact recovery of both lamp functions, and prediction accuracy on 20 held-out input states. 3 seeds.

*Preregistered outcome.* `discovery` exact recovery > `random`, and held-out prediction accuracy − `prior`
> 0 with **+0.05** threshold. A rule is called **discovered** only when the falsification pass finds no
counterexample. Failures and refused discoveries are kept in the raw rows.

## O5 — research collective versus compute-matched individuals

*Question.* Does a small specialist research collective with an independent verifier produce better held-out
decisions than a single agent given the same total episode budget?

*Design.* Four specialists with distinct strategy mixes (exploration-heavy, goal-heavy, model-heavy, risk-aware)
each solve 2 target instances; an **independent verifier** arm (a different mix) re-solves the same instances and
the collective's answer is the specialist configuration with the best verifier score, not the specialists' own
claim. Single arm: one default agent with **the same total episodes** (8 instances). Target: four held-out
families × 2 instances, 3 seeds. Unit = target instance. Metrics: held-out score, false claims (specialist
self-report minus verifier score > 0.05).

*Preregistered outcome.* `collective` − `single` held-out score > 0 with **+0.02** threshold and **0 false
claims accepted** by the verifier. If the collective does not beat the compute-matched single, the negative
result is published as the finding.

---

## Analysis

Unit = one instance (paired across arms on the same instance and seed). Per study: mean paired difference, wins/
losses/ties (1e-12), one-sided exact sign test in log space, bootstrap 95 % CI (10,000 resamples, seed 144), and
the preregistered threshold. Verdicts: `SUPPORTED` (positive mean, sign test p < 0.05, threshold met),
`SUPPORTED (significant but small)`, `NOT SUPPORTED`, `NOT SUPPORTED (treatment worse)`, `UNDERPOWERED` (n below
the registered count). No p value is displayed as 0. Every study keeps its raw per-instance rows.

## Boundaries

Constructed environments; the same team wrote the environments, the agent, the study and the evaluator; no
external benchmark; no model calls; one host; the E142 engine's own transfer machinery is reused, so O1/O2 test
E144's study design and measurement as much as the mechanism. Results are exploratory and do not amend H1–H3.
