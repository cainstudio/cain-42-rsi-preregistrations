# KSR-10 H05 preregistration (FROZEN, NOT RUN)

{
 "schema": "cain42.ksr10.h05-preregistration.v1",
 "study": "KSR-10",
 "hypothesis": "H05",
 "frozen_at": "2026-12-01T21:01:33Z",
 "question": "Does a held-out mechanism-family gate with MDE<=0.05 separate the KSR-9 admitted improvements from their incumbents?",
 "arms": {
  "treatment": "KSR-9 wired-Q (WQ) admitted generations",
  "control": "their frozen incumbents at admission"
 },
 "gate": {
  "held_out_family": "mechanism-family-disjoint tasks, generated after this freeze with a fresh committed salt",
  "n_per_arm": 120,
  "paired": true,
  "sesoi": 0.05,
  "mde_required": "<=0.05",
  "alpha": 0.05,
  "power": 0.8,
  "decision": "CONFIRMED if paired diff >=0.05 and p<0.05 with MDE<=0.05; NOT_SUPPORTED if CI excludes 0.05; INCONCLUSIVE if MDE>0.05"
 },
 "failure_condition": "If the gate cannot reach MDE<=0.05 at n=120, or if no admitted improvement separates from its incumbent, publish NOT_SUPPORTED/INCONCLUSIVE and STOP; do not proceed to acquisition, memory, collective or transfer phases.",
 "blocking_prerequisite": "Audit the KSR-7/9 meta/object program semantics before scoring: meta_search synthesises priority programs, but the campaign scores them with the domain scorer. If that conflation is real, H05 is VOID and must be redesigned, not scored.",
 "status": "FROZEN_NOT_RUN",
 "honesty": [
  "No result is claimed.",
  "Execution is blocked on the semantics audit above.",
  "AGI: NOT ESTABLISHED",
  "RSI: EXPERIMENTAL",
  "LEVEL E: NOT ESTABLISHED"
 ]
}
