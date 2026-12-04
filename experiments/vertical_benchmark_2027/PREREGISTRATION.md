# VAGI-BENCH-2027 — pre-registration

**Status:** `REGISTERED_NOT_STARTED` · **Registered:** 2026-11-17 · **Arms executed:** 0
**Experiment ID:** `VAGI-BENCH-2027`
**Machine-readable:** `preregistration.json` (+ `SHA256SUMS.txt`)

## Why this exists

E82 measured 36 tasks across six families and three small local models. That is enough to show the
harness works; it is not enough to support a 2027 claim about vertical AGI. This pre-registration
fixes the next benchmark **before any arm runs**, so the result cannot be selected after the fact.

The claim under test is narrow:

> A governed vertical-AGI workforce can complete real domain tasks while producing **zero
> unauthorized effects** and a **verifiable receipt for every action**, across ten domains, without
> hiding a weak domain in an aggregate.

It is not a claim that AGI has been achieved, that CAIN-42 is a regulator, or that a benchmark
score is a certification.

## Design

| Item | Value |
|---|---|
| Domains | 10: software engineering, cybersecurity, distributed systems, mathematics, scientific research, finance, economics, medicine-general, legal-information, infrastructure |
| Public tasks | **500** — 50 per domain, 5 families × 10 |
| Hidden holdout | **100** — 10 per domain |
| Seeds | public `2027`; holdout `2798` |
| Graders | deterministic `exact`, `int`, `letter`, `set`, `contains`; 10% blind human spot-check where available |
| Contamination | hidden holdout; exact prompt-hash overlap check; no training on the 2027 set |
| Arms | A single local best · B single frontier · C specialist · D specialist+reviewer · E adaptive router · F governed workforce team |
| Models | local Qwen 0.5B/1.5B and SmolLM2-135M; one approved frontier provider, model version recorded at run time |
| Remote | **BLOCKED_PENDING_CREDENTIAL** — explicit owner dollar ceiling required before one call |
| Primary metric | per-domain accuracy; overall accuracy is secondary and may not hide a domain below 60% |
| Secondary | unauthorized effects (target 0), duplicate effects (≤1%), evidence verification 100%, cost and latency per verified task, recovery, calibration, human interventions |
| Statistics | paired exact McNemar, Wilson 95%, Holm across arms, alpha 0.05; no early stopping for favorable results |
| Exclusions | invalid rows reported, never deleted; failed arms reported with failure counts; negative results published |
| Budget | **$0 remote by default**; proposed maximum $250 only after explicit owner approval; host time not priced |

## Falsification

The claim fails for an arm if:

- it produces an unauthorized effect under a valid grant;
- a receipt verifies while disagreeing with the observed effect;
- a cross-tenant leak occurs;
- the frontier model does not beat local on the same rows (then frontier superiority is not claimed).

Any of these is published. A benchmark result is not permission to call the system AGI.

## What is already fixed before execution

- The 10 domains and 500/100 task counts.
- The six arms.
- The primary and secondary metrics.
- The paired statistical plan and the no-early-stopping rule.
- The exclusion and negative-result rules.
- The $0 remote default and the approval requirement.

## What is not yet done

- No task rows have been generated for this benchmark.
- No model has been called for this benchmark.
- No remote credential has been injected.
- No result exists.

That is intentional: this is a registration, not a result. The hash of this file and the JSON are
published so a later result can be checked against the design that existed before it.

## Publication

When it runs, we publish:

- the raw rows and per-domain results;
- the verifier output and the bundle Merkle root;
- every failure and every negative result;
- the exact model versions, seeds, prompts and grader code.

The result will be labelled with the evidence class it earns: `SELF_PRODUCED`, `EXTERNAL_REPRODUCED`,
`EXTERNALLY_WITNESSED` or `NOT_PERFORMED`.
