# E148 Preregistration — Bounded Self-Improvement with O(1) Empirical-Bayes Noise Adaptation, Query Allocation Mechanisms, and Powered Hidden Evaluation

CAIN-42 · FIRME AI CORPORATION · Evolution 148 · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Code SHA-256 (`e148/{agent,rsi,director}.py` + `e146/tstat.py` + `e145/{rsi,families}.py`):
`a5bab5926d1a08a0a496cd172cc19c308ae00a9c4e72fe612e4a1d4f5253f0d5`.

Isolated engine instance `/root/.cain-e148` (fresh evaluator key and salt; `CAIN_E141_ONLY_FAMILIES=e148_rsi`). Committed before any E148 unit runs.

## 1. Why (Diagnosis of E145–E147)

* **E145** (`2,188` units): per-task sign-test promotion rule rewarded early stopping and degraded the agent (`-0.0289` vs G0).
* **E146** (`408` units): mean-based paired-t acceptance rule stopped harm (`1/96` promoted, a false positive; `-0.0038` vs G0), moving the bottleneck from the acceptance rule to the proposer and search space.
* **E147** (`144` units): diagnosing proposer + 3 switchable genes yielded `H1 INCONCLUSIVE` (`+0.0035` over 8 diagnostic branches, `p=0.1753`, `1/128` promoted). Two structural causes were identified:
  1. **Flat headroom + compute penalty:** E145/E147 `G0` (exact Bayes + EIG with fixed `eps=0.05`) was already near-optimal on the low-noise `{0.0, 0.1, 0.2}` regime (~`+0.02` headroom), and E147's `noise="mixture"` gene divided `n_cand` by `3` (`32 // 3 = 10`), penalizing it.
  2. **Underpowered promotion gate:** `N_HIDDEN = 80` binary-outcome tasks had only ~10–15% statistical power to detect a `+0.02` to `+0.04` gain, so `7/8` branches stayed at `G0` even though the one promoted branch (`diagnostic-2`) held `+0.0283` on the fresh audit.

## 2. Pre-Design Dev-Only Headroom & Power Probe (Disclosed)

Before preregistering E148, a **dev-only** probe (`artifacts/e148/headroom_probe.json`; 67 configs on 240 dev tasks set A, top 10 re-scored on 240 disjoint dev tasks set B; evaluator salts and hidden/unfamiliar tasks never generated or touched) measured:
* `G0` (identical to E145/E147 `G0`: `w_ig=1.0, eps=0.05, stop=0.95, n_cand=32`, fixed noise, uniform query sampling, threshold stopper): `0.51153` on set B (`ident 0.6958`).
* Best fixed-noise (parameter-only) configs on set B: `+0.0035` to `+0.0231` (`p = 0.20–0.44`, power at `N=320` only `0.07–0.25`).
* Best O(1) mechanism configs (`noise_mode="eb_online"`, `query_mode="repeat_uncertain"`): **`+0.05792`** on set B (`ident +0.0458` to `+0.0750`, one-sided `p = 0.0105`, estimated statistical power **`0.8502`** at `N_HIDDEN = 320`).

## 3. Task Regime & Equal-Compute Mechanism Genes

* **In-domain tasks (`bool`):** same E145 Boolean-rule active identification (`F ∈ {5, 6}`) with heterogeneous observation noise `noise ∈ {0.0, 0.05, 0.20, 0.30}` and `budget ∈ {12, 16, 20}` (noise rate unknown to the agent).
* **Unfamiliar domain (`thr`, never seen by the improver):** same E145 2D linear threshold laws (`_UNF_H`, `_UNF_X`) with the same heterogeneous noise `noise ∈ {0.0, 0.05, 0.20, 0.30}` and `budget = 14`.
* **Starting agent (`G0`):** exact E145/E147 `G0` (verified bit-for-bit identical on E145 tasks by `tests/unified_apex/test_e148_rsi.py`).
* **Equal compute per decision:** strictly `32 × |H|` candidate-hypothesis evaluations for every config (no gene receives extra evaluations; `parent_2x_compute` at `64 × |H|` is logged as a control on every generation).
* **Switchable mechanism genes** (designed general Bayesian active-learning library; the system selects, composes, and tunes them; it does not write new code):
  * `noise_mode`: `fixed` | `eb_online` (O(1) empirical-Bayes Beta-smoothed online noise estimator with zero candidate reduction) | `tempered` (safe-Bayes likelihood tempering `eta ∈ [0.35, 1.0]`).
  * `query_mode`: `uniform` | `repeat_uncertain` (allocates `repeat_k` slots of the 32-candidate pool to re-test the most uncertain previously asked queries) | `margin_focus` (retains top-4 high-scoring queries from the previous step within the 32-candidate pool).
  * `stopper`: `threshold` | `voi` (value-of-information stopping) | `margin_gap` (top-1 vs top-2 posterior ratio after `min_steps`).
  * `score_mode`: `eig` | `top2_discriminate` (adds `w_top2 * |p(y=1|h1) - p(y=1|h2)|` crucial-experiment score).

## 4. Arms, Screen & Acceptance Rule (16 branches × 6 generations + 16 final audits = 112 units)

* **Arms:** `diagnostic` (8 branches, treatment: classifies 4 dev failure modes `wrong_early_stop`, `wrong_noisy_exhausted`, `wrong_clean_exhausted`, `right_wasteful` and proposes 12 targeted + 12 random candidates) · `paramonly` (4 branches: same screen, genes frozen at parent) · `randomgenes` (4 branches: same screen and genes, random proposals).
* **Screen:** successive halving `24 → 8 → 2 → 1` on `32 / 96 / 192` dev tasks, then fresh confirmation on `160` dev tasks; submitted only if confirmation beats parent.
* **Acceptance rule (E146/E147 rule unchanged, powered at `N_HIDDEN = 320`):**
  1. `a_mean_gain_t_test`: paired one-sided t-test `p < 0.05` (`mean > 0`) on `320` fresh hidden tasks,
  2. `b_identification_non_inferior`: `ident(child) >= ident(parent) - 0.02`,
  3. `c_unfamiliar_non_inferior`: `mean(child_unf - parent_unf) >= -0.02` on `100` unfamiliar tasks,
  4. `d_dev_improved`: confirmation dev mean strictly improved.
* **Final audit:** `320` fresh hidden tasks + `320` fresh unfamiliar tasks (`final` vs `G0`).

## 5. Hypotheses

* **H1 (primary confirmatory):** the 8 `diagnostic` final configs beat `G0`: one-sample one-sided t-test over the 8 branch mean gains (`alpha = 0.05`). `SUPPORTED` if `mean > 0` and `p < 0.05`; `CONTRADICTED` if `mean < 0` and reverse `p < 0.05`; else `INCONCLUSIVE`.
* **H1b:** diagnostic final identification non-inferior (`>= G0 - 0.02`).
* **H1d:** diagnostic unfamiliar-domain transfer non-inferior (`>= -0.02`).
* **H1c:** exact one-sided Mann–Whitney comparing E148 diagnostic gains vs E147 diagnostic gains.
* **H2 / H3 (exploratory, 8 vs 4):** `diagnostic > paramonly` and `diagnostic > randomgenes` (exact Mann–Whitney).
* **Controls reported on every generation:** `child − parent`, `child − first proposal (random)`, `2x compute − parent`, `child − 2x-compute parent`.

## 6. Honesty Bounds

A `SUPPORTED` H1 establishes **bounded, governed self-improvement** on this active-identification research agent: the system diagnosed its own failures, selected and composed general mechanisms from a designed library at equal compute per decision, passed a fenced hidden-task gate without degrading identification or unfamiliar-domain transfer, and beat `G0` on fresh sealed audits across independent branches. It is **not** open-ended RSI, new-code synthesis, weight training, or AGI. **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**
