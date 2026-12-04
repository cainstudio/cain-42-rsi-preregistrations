# Preregistration — the two approved next experiments (SIA-19, SIA-20)

**Status:** frozen design, **not run**. No result is claimed here. A study is published only after its
sealed bundle passes its own verifier and an OMEGA seal is issued.
**Status line:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.

These two experiments follow directly from the sealed record:

- CSP-2 (1063) and CSP-3 (1072) locate the confirm-to-decide gain on a **simulated** dose-response
  (large at δ=0.15, non-inferior at 0.25, gone at the 0.10 SESOI boundary).
- SIA-11R (1077) shows the factor control variate does **not** transfer to a real decision that is
  already easy (plain mean selects FULL 95.4%; adjusted 92.4%), and SIA-13R (1248) repairs the
  replication collapse with shrinkage but claims no lift.
- BAR-1 (1065) shows a wrong SESOI is asymmetric: over-declaring destroys material, under-declaring
  barely admits weak candidates at that sample size.

---

## SIA-19 — Confirm-to-decide on the real CLADDER decision, at a declared MDE

**Question.** On the official CLADDER v1 release, does precision-targeted confirmation change the
**decision** (which normaliser configuration to deploy) versus a fixed split and versus the plain
mean, at a declared material difference?

**Why it is not a repeat.** SIA-11R/13R measured **estimation** on 100-question subsamples. SIA-19
measures the **promotion decision** with a stopping rule, on the same read-only ACX rows, and is
powered for a 3-point decision difference rather than a precision ratio.

**Data (read-only, another session's evidence).** Eight ACX configurations, per-question
correctness on CLADDER v1 (combo_a, 2,040 questions) and the held-out `unseen_b` family. The ACX
rows are not copied or republished; only derived draws are.

**Design.**
- Unit: one draw of 100 questions from the fixed bank; 1,000 draws per salt (2 salts).
- Arms: plain mean (λ=0), fixed 60/40 split with Bonferroni over 8, confirm-to-decide (CTD) with
  the same gate, CTD with SIA-13R shrinkage (λ selected out-of-sample), oracle (deploy the
  configuration with the best held-out accuracy).
- Estimand: the fraction of draws on which the arm selects the best configuration (or a
  configuration within 0.005 of it).
- **SESOI: 0.03.** Power target 80% at δ=0.03. Using the paired-difference variance estimated from
  SIA-11R/13R draws (σ≈0.19), required n ≈ 2·(2.80)²·σ²/δ² ≈ 631; 1,000 is a deliberately
  conservative 1.6× margin. The observed σ is re-reported and the achieved MDE is declared in the
  report; if the MDE exceeds 0.03 the pre-declared outcome is UNDERPOWERED.

**Hypotheses (all gated).**
- H1: CTD−split decision accuracy ≥ 0.03, CONFIRMED both salts.
- H2: CTD ≥ plain mean − 0.005 (no harm on a decision the plain mean already solves).
- H3: shrunk CTD ≥ CTD − 0.005 and ≥ plain mean − 0.005 (shrinkage does not hurt).
- H4: 0 draws on which an arm deploys a configuration more than 0.02 below the best available.
- H5: replication on salt 2.
- H6: the achieved MDE is ≤ 0.03; otherwise the study is reported UNDERPOWERED and no gain is
  claimed.

**Falsifier.** If the plain mean already selects the best configuration in ≥97% of draws on both
salts, the experiment cannot separate a 3-point effect and the honest outcome is INFORMATIVE_NULL
(the decision is saturated); this is a valid, publishable result and must not be relabelled.

**Limits.** One real benchmark; eight configurations; a constructed surface change; no
cross-fitting; the ACX rows are another session's evidence; 1,000 draws is a design choice.

---

## SIA-20 — The resolution floor: can a bar be set from the experiment's own precision?

**Question.** A promotion bar is a claim about materiality, but a campaign also has a **resolution**
(the smallest effect its own sample can distinguish from zero). Does setting the promotion bar to
`max(declared_SESOI, z·SE_est)` — never promoting on an interval narrower than its own resolution —
reduce false promotions at small budgets without losing true ones at large budgets?

**Why it is not a repeat.** BAR-1 varied a **fixed** declared bar; CSP-3 located the SESOI boundary.
SIA-20 makes the bar **adaptive to the campaign's measured resolution**, which no sealed study has
tested.

**Design.**
- World: SIA-6 single-factor; K=40; 3 material (+0.15/+0.20), 10 weak (0.04), 27 null; loadings
  homog/mild/strong; 2 fresh salts; 60 worlds per cell.
- Budgets: 1,200 / 2,400 / 4,800 (the resolution changes with n).
- Arms: CTD with the fixed declared bar 0.10; CTD with `bar_t = max(0.10, 2.0·SE_t)` recomputed
  each confirmation block; CTD with `bar_t = max(0.10, 2.5·SE_t)` (a stronger floor); fixed split.
- Scoring is always against the principal's 0.10 bar: material found, weak promoted, null promoted,
  budget spent.

**Hypotheses.**
- H1: at 1,200 the floor arms promote strictly fewer weak candidates than fixed-bar CTD, both salts.
- H2: at 4,800 the floor arms lose ≤0.05 material candidates versus fixed-bar CTD (no harm when
  resolution is ample).
- H3: the 2.0·SE floor is never worse than the 2.5·SE floor on material at 4,800, and not worse on
  weak at 1,200 (a dominance check between floors).
- H4: 0 null promotions in every arm.
- H5: replication.

**Falsifier.** If the fixed bar already promotes ≤0.05 weak candidates per world at 1,200, the floor
has nothing to fix and the honest outcome is INFORMATIVE_NULL.

**Limits.** Simulated world; one resolution rule family (z·SE with z ∈ {2.0, 2.5}); the SE estimate
comes from the same data it guards, so the floor is a heuristic, not a guarantee; one host.

---

## Execution rule for both

1. Freeze salts, engine hashes and this design **before** any sealed world.
2. Report the achieved MDE and required n next to every contrast; no MDE, no seal.
3. Publish a negative or an informative null as readily as a positive; never relabel.
4. Seal only after the bundle's own standalone verifier passes from a clean copy and the tamper
   suite rejects every mutation.
5. If the session budget cannot complete sealing and publication, publish nothing and keep this
   preregistration as the record.
