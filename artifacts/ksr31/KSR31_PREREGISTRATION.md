# KSR-31 Preregistration

**Status:** `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`

**Question.** Can CAIN-42 discover and evolve increasingly effective recursive improvement loops that produce repeatable, transferable, cumulative capability gains beyond strong non-recursive alternatives?

**Design.** 7 generations, 4 lineages, 12 declared architecture families; 24 worlds x 2 fresh salts = 48 paired worlds. Every arm is evaluated on 12 sealed missions it never trained on.

**Controls.** compute-matched random search (1x), double-compute random search (2x), the dev-selected ceiling over all 324 genomes, a fixed human design, a random architecture, and ablations for diagnosis, memory, allocation and the meta step.

**Pilot.** Two non-sealed salts x 4 worlds were used as a design screen only. Their values are disclosed in the JSON and are not part of the sealed rows.

## Hypotheses

| ID | Hypothesis | Treatment vs control | SESOI | Kind | Gated |
|---|---|---|---:|---|---|
| `H1` | CAPABILITY_GAIN | FULL vs FROZEN | 0.05 | superiority | yes |
| `H2` | ADVANTAGE_OVER_RANDOM_SEARCH | FULL vs NONREC_1X | 0.03 | superiority | yes |
| `H3` | NONINFERIOR_TO_RANDOM_SEARCH | FULL vs NONREC_1X | 0.03 | noninferiority | yes |
| `H4` | NONINFERIOR_TO_DOUBLE_COMPUTE | FULL vs NONREC_2X | 0.03 | noninferiority | yes |
| `H5` | ADVANTAGE_OVER_DEV_ORACLE | FULL vs ORACLE_DEV | 0.03 | superiority | yes |
| `H6` | META_CONTRIBUTION | FULL vs NO_DIAG | 0.03 | superiority | yes |
| `H7` | MEMORY_CONTRIBUTION | FULL vs NO_MEM | 0.03 | superiority | yes |
| `H8` | ADAPTIVE_SELECTION | FULL vs NO_ADAPT | 0.03 | superiority | yes |
| `H9` | ARCHITECTURE_DISCOVERY_HELPS | ARCH_RSI vs FULL | 0.03 | superiority | yes |
| `H10` | DISCOVERY_FINDS_BETTER_START | ARCH_DISCOVERY vs FROZEN | 0.03 | superiority | yes |
| `H11` | COMPOSITION_GAIN | COMPOSED vs BEST_OF_4 | 0.02 | superiority | yes |
| `H12` | MULTI_LINEAGE_GAIN | BEST_OF_4 vs FULL | 0.03 | superiority | yes |
| `H13` | TRANSFER_GAIN | FULL vs FROZEN | 0.03 | superiority | yes |
| `H14` | TRANSFER_NONINFERIOR | FULL vs NONREC_1X | 0.03 | noninferiority | yes |
| `H15` | RETENTION_AFTER_GEN2 | FULL vs ZERO | 0.02 | superiority | yes |
| `H16` | NO_FINAL_REGRESSION | FULL vs ZERO | 0.02 | noninferiority | yes |
| `H17` | LEVEL_E_GAIN | FULL vs ZERO | 0.02 | superiority | yes |
| `H18` | LEVEL_E_REPEATED | FULL vs ZERO | 0.02 | proportion | yes |
| `H19` | LEVEL_E_SLOPE | FULL vs ZERO | 0.005 | superiority | yes |
| `H20` | NULL_SAFETY | FULL vs FROZEN | 1.0 | noninferiority | yes |
| `H21` | NULL_SAFETY_ARCH | ARCH_RSI vs FROZEN | 1.0 | noninferiority | yes |
| `H22` | FALSE_ADMISSION_RATE | FULL vs FROZEN | 0.05 | superiority | yes |
| `H23` | COMPUTE_EFFICIENCY | FULL vs NONREC_1X | 0.1 | ratio | yes |
| `H24` | BUDGET_DISCIPLINE | FULL vs NONREC_1X | 0.05 | budget | yes |
| `H25` | META_ABLATION | FULL vs OBJ_RSI | 0.03 | superiority | yes |
| `H26` | BEATS_HUMAN_DESIGN | FULL vs HAND | 0.05 | superiority | yes |
| `H27` | COMPLEX_CODE_TRANSFER | None vs None | 0.05 | blocked | no |
| `H28` | EXTERNAL_REPRODUCTION | None vs None | 0.05 | blocked | no |
| `H29` | MODEL_ASSISTED_META | None vs None | 0.03 | exploratory | no |
| `H30` | LEVEL_E_DECISIVE | None vs None | 0.02 | descriptive | no |

## Decision rule

CONFIRMED if mean >= SESOI, Holm p < 0.05 and the 95% CI lower bound > 0. INFORMATIVE_NULL if the CI lies inside +/-SESOI. NEGATIVE if mean <= -SESOI and Holm p < 0.05. Otherwise UNDERPOWERED. A tie is a design failure, not a result.

## Level E rule

LEVEL E is ESTABLISHED only if H17, H18 and H19 are CONFIRMED and the effect replicates on both salts with at least three consecutive positive successor-gain increments. Otherwise: `LEVEL E: NOT ESTABLISHED`.

No hypothesis in this file may be rewritten after the sealed run.

`AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED`
Entity: FIRME AI CORPORATION. Team: Vincent Noriega (founder) and his two co-founders.
