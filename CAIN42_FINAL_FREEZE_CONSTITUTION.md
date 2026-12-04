# CAIN-42 Final Freeze Constitution (E42, 2026-10-05)

Future work on CAIN-42 is accepted only if it shows a **measured** improvement in at least one of: security,
safety, verification, performance, reliability, scalability, interoperability, reproducibility, commercial
utility, IP defensibility, developer usability, customer value.

## Rules

1. **Evidence before status.** A status is derived from a run (tests, probes, measurements) recorded in the
   repository. Typed statuses are rejected. `UNKNOWN` stays `UNKNOWN`.
2. **Enforcement entry points are tested, not helpers.** Every attack/invariant must exercise the real gate and
   must fire its *targeted* mechanism; every new check ships with a mutation test that shows it is load-bearing.
   Literal-`True` invariants are reported `UNCHECKED`, never counted.
3. **No authority from structure.** Agreement, consensus, aggregation, optimization, reputation, emergency and
   recovery never create authority. Only owner/governance signatures over explicit scopes do.
4. **Fail closed.** UNKNOWN, STALE, DEGRADED, CONTESTED, INCONCLUSIVE never authorize.
5. **Public claims ≤ evidence.** Homepage, product cards and registry claims must match the module's own
   statement of what it is. No "guaranteed", "hardware", "zero-knowledge", "production-proven", "patented",
   "industry standard" or valuation language without evidence of exactly that.
6. **Wire before widen.** No new evolution/fabric while the core governed path (mission ledger → verification
   quorum → privilege-separated boundary) is not running in the hosted product.
7. **Reject inflation.** No new acronyms, layers or "evolutions" for documentation-only changes. Renaming a
   known technique is not a mechanism.
8. **Never rewrite history.** Failed tests, superseded claims and corrected overclaims stay visible.
9. **Concurrency hygiene.** Sessions claim paths before writing; commit with `git commit -- <paths>`; read orphaned
   work before replacing it.

## Exit criteria to lift the freeze on new feature families

- The governed path runs in the hosted gateway behind a separate-uid boundary, with a customer-shaped tool.
- One third party re-runs a verifier on real evidence.
- CATCP v2 has signed controls and pinned issuer keys.

## Recorded exceptions

- **2026-10-05, E40 (hierarchical billion-agent governance):** the owner chose to proceed with E40 scoped to parts
  with a measurable effect (hierarchical proof aggregation, non-amplification across levels, governed shard
  migration, common-dependency blast radius, logical-agent simulation) before rule 6 is satisfied. All scale
  results are SIMULATION; nothing is wired into the hosted product.
