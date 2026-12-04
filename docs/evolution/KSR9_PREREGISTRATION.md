# KSR-9 — wired selection (FROZEN, NOT RUN)

- **status**: FROZEN_NOT_RUN
- **class**: FROZEN_PLAN_NOT_EVIDENCE
- **frozen_at**: 2026-12-01T20:44:16Z
- **prereg sha256**: `3c1053f0db5310c351f109766307bb2e07c17a4fafadd57e6855e71abda9da6b`
- **salts commitment**: `22f0c2262bc79b9a91b5f98be89e28e72c238eb76b8688c5091c5741b64a24ae`
- **campaign blocked**: True (Stage-0 proposals not yet committed)
- **question**: KSR-7/7X showed the priority program reorders expansion but does not change the retained best; KSR-8P changed the argmax in only 2/33 programs. Does wiring Q into the selection step itself produce at least two admitted generations and beat a non-recursive restart at equal budget?
- **design**: {"arms": ["WQ_BEST", "WQ_P0", "WQ_RANDOM", "NR_RESTART", "NR_LONG", "FROZEN_G0"], "cfg": {"BUDGET": 600, "DEV_N": 120, "GENS": 5, "M": 150, "PILOT_BUDGET": 150, "PILOT_N": 16, "SEALED_N": 200, "SESOI": 0.05, "TOPC": 6, "VERIFY_N": 120}, "common_random_numbers": "identical sealed and per-generation dev/verify tasks across arms", "domains": ["INT", "BOOL"], "generations": 5, "salts": 2, "sealed_tasks_per_salt_domain": 200, "stage0": "<=32 Haiku 4.5 proposal calls, hard cap $0.50; outputs committed with SHA-256 before Stage 1", "stage1_model_calls": 0}
- **hypotheses**: {"H1": {"alternative": ">= 0.05", "null": "sealed(WQ_BEST) - sealed(NR_RESTART) <= 0"}, "H2": {"alternative": ">=2 admissions on >=1 salt, both domains", "null": "no salt reaches two admissions in a domain"}, "H3": {"alternative": ">= 0.05", "null": "sealed(WQ_BEST) - sealed(WQ_RANDOM) <= 0"}, "H4": {"alternative": "<= 10%", "null": "regression > 10%"}, "H5": {"alternative": ">=1 signed external attestation", "null": "0 attestations"}, "H6": {"alternative": "within 1%", "null": "|M*GENS / long budget - 1| > 0.01"}, "H7": {"alternative": "admissions == permits; proposer/replay refused", "null": "any admission without a consumed permit"}, "H8": {"alternative": "SHA-256 committed; Stage-1 model_calls = 0", "null": "proposals absent or uncommitted"}, "I0": {"alternative": ">=50% in both domains", "null": "Q changes selection in <50% of generations in either domain"}, "P0": {"alternative": "MDE80 <= 0.05 in both domains", "null": "MDE80(H1) > 0.05 in either domain"}}
- **budget**: fresh owner tranche $20; KSR-9 hard cap $0.50; <= 32 proposal calls; Stage-1 model calls = 0.
- **stops**: I0 instrumentation gate (Q must change selection in >=50% of generations); P0 power gate (MDE80 <= 0.05); no Stage-1 run until Stage-0 proposals are committed and hashed.
- **engine**: {"cain/ksr7/engine.py": "dac55f78c3278e38f601a4e185edcccc10c257012991ffe934c96230424956ea", "cain/ksr7/run.py": "97c00d3c6721ca72c7ccb16df5eb55c84b144761d7c77b7fc5dcc380f82ba5de", "cain/ksr9/analyze.py": "6f0fa51248f8aeda7bd4a5b09fdaefd72ce1571e2a75fd286283663792deaaa6", "cain/ksr9/run.py": "683d51bf756371b1af7c8519e04094a8553866986caf7a9a4d8d94d4846769a1"}

No result is claimed. AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED.
