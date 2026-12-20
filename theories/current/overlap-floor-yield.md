# Does overlapping another whale's coda make it yield the floor?

**Status:** Pre-registered plan (outcomes not yet inspected).  
**Owner:** @Darknesslog

## Question and competing explanations

In sperm whale vocal exchanges ([S01](../../SOURCES.md#s01-dominica-dialogues)), one whale (Whale B) sometimes begins a coda *while another whale (Whale A) is still clicking* (`TsTo_A < TsTo_B < TsTo_A + Duration_A`). We ask whether such an **overlapping entry** predicts that Whale A yields the floor (the next annotated coda is produced by Whale B again, rather than Whale A or another whale taking the next turn).

- **Hypothesis (interruption / floor-yielding):** Overlapping speaker entries (`overlap = 1`) are followed by Whale B keeping the floor (`Whale_next == Whale_B`) more often than non-overlapping speaker entries (`overlap = 0`), beyond Whale B's own continuation tendency, coda length/duration, Whale A's prior streak, and recording context.
- **Competing explanation (null / turn-alternation baseline):** Who speaks next after a speaker switch depends on each whale's baseline turn-continuation rate, coda duration/length, and shared recording context — not on whether Whale B overlapped Whale A.

## Pre-registered design (frozen before viewing outcomes)

- **Data:** [S01 Dominica dialogues](../../SOURCES.md#s01-dominica-dialogues) (`sperm-whale-dialogues.csv`, SHA-256 `1856c8bf915cc5ae6f928aaa2036cbbc6ad8840bb6e4f6a96aaeb96953215da2`).
- **Primary development split:** The 7 development dates from [experiments/README.md](../../experiments/README.md#which-recordings-count) (`2014-04-16` through `2015-03-31`). The 6 later dates (`2015-04-01` onward, previously scored in [F04](../failed/dive-state.md)) will be reported separately as a non-unseen check.
- **Eligible opportunities:** Consecutive codas `(A, B)` in the same `REC` (with `>= 2` distinct `Whale` labels) where `Whale_B != Whale_A`, `TsTo_B > TsTo_A`, `TsTo_B - (TsTo_A + Duration_A) <= 10.0 s`, and there is a subsequent coda `C` in the same `REC` with `TsTo_C > TsTo_B` and `TsTo_C - (TsTo_B + Duration_B) <= 10.0 s`.
- **Acoustic distinction (at `TsTo_B + Duration_B`):** `overlap = 1` if `TsTo_B < TsTo_A + Duration_A`, else `0`.
- **Outcome:** `floor_kept = 1` if `Whale_C == Whale_B` (Whale A yields the floor), else `0`.
- **Controls and scores:**
  1. Observed difference `Delta = P(floor_kept | overlap = 1) - P(floor_kept | overlap = 0)` vs a **within-`(REC, Whale_B)` permutation null** (2,000 permutations).
  2. **Leave-one-date-out cross-validation (LODO-CV)** Brier score and log-loss comparing a logistic baseline (`B_nClicks`, `B_duration`, `A_duration`, `A_streak_before_B`) against `baseline + overlap`.
  3. **Single-tag-per-date deduplication** (highest eligible count per date).
- **Failure condition:** The hypothesis fails if `Delta <= 0`, if the within-`(REC, Whale_B)` permutation two-sided `p >= 0.05`, if LODO-CV Brier score does not improve (`Brier_cue >= Brier_base`), or if the effect disappears under single-tag-per-date deduplication or reverses on a majority of development dates.
