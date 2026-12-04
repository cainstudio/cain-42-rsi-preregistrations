# CAIN-42 E144 — Preregistration (H1–H3)

**FIRME AI CORPORATION · CAIN-42 · E144.** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · neural weights modified: NO ·
model calls: 0 · paid API: $0.00. Committed **before any E144 campaign experiment exists**; the commit hash is written
into every experiment's preregistration record (`CAIN_E144_PREREG_COMMIT`).

All three studies run as families of the E141 durable engine in an isolated instance (`/root/.cain-e144`): fenced
leases, heartbeats, checkpoints, separate evaluator process (Ed25519 key + secret salt the workers never see),
hash-chained events. Environments are the ten constructed E142 world families (unfamiliar primitives, hidden goals,
partial observability, rule changes, permuted interfaces). They are constructed environments, not external benchmarks.

## H1 — self-directed research director (Phase 1)  · family `e144_director`

*Question.* Does a research director that chooses which open question to probe next resolve more questions correctly
(minus false discoveries) than a fixed research schedule, at the same probe budget?

*Design.* Each experiment draws 12 open questions ("on family f, level L, does exploration strategy a beat b?"). One
probe = one paired episode on an unseen instance; budget 96 probes for every policy; identical probe values (shared,
deterministic). Decision rule for all policies: settled when n ≥ 4 and |mean|/se ≥ 2.5; decision = sign. Policies:
**director** (picks the unsettled question with the highest chance that 4 more probes settle it, under its current
mean and spread), **fixed** (8 probes per question, predetermined round-robin), **random** (uniform over unsettled).
Truth (evaluator only): 24 salt-derived sealed paired probes per question; "no effect" if |mean| < 0.02 or |t| < 2.
Per-question score: +1 correct decision on a real effect, −1 any decision on a no-effect question or wrong sign, 0 undecided.
The evaluator recomputes **every** claimed probe value and replays all three policies exactly. Scoring convention (explicit): a decision in the correct direction on an effect the sealed test calls "no effect" (|mean| < 0.02 or |t| < 2) counts as a false discovery (−1); this penalises policies that settle small effects.

*Primary contrast:* director − fixed. *Secondary:* director − random; correct and false-discovery counts; probes used.

## H2 — improver improvement (Phase 5, RSI outcome B)  · family `e144_meta`

*Question.* Does a meta-lineage that improves the **improver** produce an improver that generates more improvement
on world families the meta-lineage never saw than the original improver?

*Design.* An improver θ = (step σ, prior over the nine agent knobs; branch count **fixed at k = 3** so no improver gets
more test-time compute) runs a 2-generation lineage from G0 on one draw of three splits (10 dev / 10 val / 10 test
instances): single-knob children ranked on dev, promoted only if the paired validation delta is positive with t ≥ 1;
**yield** = paired mean test score of the final configuration minus G0 (the test split is never used inside the run).
Meta-lineage: θ0 = (σ 0.3, uniform prior); 2 meta-generations × 3 candidates, all candidates of a generation measured
on the **same** META_TRAIN draw (common random numbers); the best is re-measured against the parent improver on a
separate shared draw and promoted only if the paired test difference is positive with t ≥ 1. **meta** candidates move the knob prior toward knobs whose children helped in earlier improver runs (a
research memory of what kinds of change work) plus k/σ moves; **meta_random** (compute-matched: same number of
improver runs, same gate) uses random θ perturbations. The evaluator recomputes **both** meta-lineages entirely
(θ trajectory, promotions, episode budget) and then lets θ0, θ_meta, θ_random and every promoted θ_g run 2 improver
lineages each on the four **META_HELDOUT** families (never used by the meta-lineage); the configurations they produce
are scored on 16 salt-derived sealed instances (unit = instance score; 32 per arm).

*Primary contrast:* θ_meta − θ0. *Secondary:* θ_meta − θ_random; θ_meta − G0; per-generation sealed means; episodes
per arm at train time and test time (reported). Per-experiment p over the concatenated runs is descriptive only.
*Claim rule.* "The improver became better at producing improvements on unseen domains" is stated only if H2 **and**
H2b (vs compute-matched random improver search) are supported. Even then it is a bounded result (pathway 2: harness
parameters; no code generation, no weights, no model calls), not unrestricted RSI.

## H3 — evidence-grounded self-assessment (Phase 8)  · family `e144_selfmodel`

*Question.* Can the agent predict its own score on an unseen world, from its own experience only, better than a
constant base-rate guess?

*Design.* The E142 agent (fixed config) explores; features come only from its own experience (online prediction
accuracy, goal-hypothesis confidence, state coverage, rule revisions, action count). **calibrated**: logistic map
fitted on 40 development instances (soft labels = their scores); **raw**: goal confidence (or coverage);
**constant**: mean development score. The evaluator re-runs the agent on 40 sealed instances, computes features and
true scores itself, applies the exported coefficients (**all 40 dev rows** and the fit are recomputed first).
Instance score = −(prediction − true score)².

*Primary contrast:* calibrated − constant. *Secondary:* calibrated − raw; selective prediction (half the sealed
instances on which the self-model is most decisive).

## Review before registration

The design was reviewed read-only by the E143 session before this commit. Adopted: k frozen (test-time compute
confound), common random numbers + paired t ≥ 1 gates + a separate test split for yield (selection noise, optimistic
yield), recompute every H1 probe and every H3 dev row (fabrication of unchecked rows), explicit H1 scoring
convention, smaller H2 sizes and a 10 h window (single evaluator cost), family caps in the instance environment.

## Analysis (all hypotheses)

- Unit of analysis = **one experiment**: its mean paired difference (treatment − control) over its units.
- Across experiments: one-sided exact sign test in log space on the per-experiment means (ties excluded), bootstrap
  95 % CI of the mean (10,000 resamples, seed 144), Cohen's d_z; **Holm** across the three primaries (α = 0.05).
- Practical thresholds: H1 ≥ 0.05 (per question), H2 ≥ 0.01 (sealed score), H3 ≥ 0.005 (Brier reduction).
  "SUPPORTED" requires Holm significance and a positive mean; below the threshold it is "significant but small".
- Required experiments: H1 20, H2 12, H3 20 (caps 24 / 14 / 24). Fewer → UNDERPOWERED, reported as such.
- **Stopping rule.** The confirmatory analysis is frozen at the first export after every family reaches its required
  count, or at campaign start + 10 h, whichever comes first; only experiments verified at or before that cutoff count
  (`H_ANALYSIS_CUTOFF.json`). Later experiments are reported as post-cutoff, never merged.
- No p-value is displayed as 0; failed, rejected and dead-lettered experiments are reported.

## Boundaries

Candidates never touch the evaluator key, the salt, the promotion rule, the kill switch, resource or spending limits.
Official frontier benchmarks (ARC-AGI-1/2/3, SWE-bench Pro, OSWorld) are **not** run in E144 (no authorized model
access, $0 budget) and are reported BLOCKED. Independent reproductions: 0 unless an outside party reproduces.
