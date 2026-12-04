# KSR-11 ensemble-control preregistration (NOT RUN)

{
 "schema": "cain42.ksr11.ensemble-preregistration.v1",
 "study": "KSR-11-control",
 "status": "PREREGISTERED_NOT_RUN",
 "frozen_at": "2026-12-01T21:56:41Z",
 "purpose": "Make the human+restart+2x ensemble a formal control, not a post-hoc comparison, and gate any Level claim on external reproduction.",
 "fresh_salts_commitments": [
  "931d5d0acc2214d91a24f0959c1836aa03632fde11dbe833e8cfb8b841406438",
  "92f485af83ac018515c67a871243cc248eba7ac07b669d797beb5b1c8662cac8",
  "b0d41abf310c884c9e9b13aa9fc0262e13cca4a3e2b2f9137aa8dc41404bb822"
 ],
 "salts_revealed_after_run": true,
 "arms": {
  "treatment": "recursive lineage (the candidate improvement process)",
  "ensemble_control": "human-designed best + non-recursive restart + double-compute, combined by the pre-declared rule",
  "frozen_g0": "frozen baseline",
  "random": "random selection"
 },
 "design": {
  "paired_unit": "one sealed task",
  "n_per_arm": 120,
  "domains": [
   "INT",
   "BOOL"
  ],
  "generations": 5,
  "sesoi": 0.05,
  "alpha": 0.05,
  "power": 0.8,
  "mde_required": "<=0.05",
  "holm": true,
  "ensemble_rule": "pre-declared: take the best of the three components on development, evaluate unchanged on sealed; no per-task selection"
 },
 "gates": {
  "PRIMARY_no_regression": {
   "rule": "treatment - ensemble >= -0.02 on both domains",
   "type": "non-inferiority",
   "failure": "if worse than -0.02, STOP; no Level claim"
  },
  "SECONDARY_ci_lower_vs_ensemble": {
   "rule": "95% CI lower bound of treatment - ensemble > 0.00 on both domains",
   "type": "superiority",
   "failure": "if CI includes 0, classify as INCONCLUSIVE, not a Level gain"
  },
  "EXTERNAL_reproduction": {
   "rule": "one signed outside attestation reproducing the primary result before any Level claim",
   "status": "BLOCKED until an outside party signs"
  }
 },
 "promotion_rule": "A Level claim requires: PRIMARY pass, SECONDARY pass, fresh-salt replication, and EXTERNAL_reproduction signed. Otherwise publish PARTIAL/NOT_SUPPORTED/INCONCLUSIVE.",
 "seal_rule": "Seal and publish only after the run, verifier and tamper suite pass; the exploratory table motivates the run, it is NOT the result.",
 "honesty": [
  "NOT RUN. No result is claimed.",
  "The ensemble is a control, not a competitor to cherry-pick.",
  "AGI: NOT ESTABLISHED",
  "RSI: EXPERIMENTAL",
  "LEVEL E: NOT ESTABLISHED"
 ]
}
