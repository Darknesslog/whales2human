# Does changing click count elicit a faster reply from another whale?

**Status:** Pre-registered plan (outcomes not yet inspected).  
**Owner:** @Darknesslog

## Question and competing explanations

In sperm whale vocal exchanges ([S01](../../SOURCES.md#s01-dominica-dialogues)), a caller often repeats the same click count (`nClicks`) across consecutive codas, but occasionally switches to a different click count. We ask whether a caller **switching its own click count** (`changed_count = 1`) predicts a **faster reply** (shorter `reply_latency`) from another whale than repeating the same click count (`changed_count = 0`).

- **Hypothesis (novelty / attention cue):** When a caller changes its click count relative to its own previous coda (`nClicks_curr != nClicks_prev_same`), the other whale replies with a shorter latency (`Delta < 0`), even after accounting for coda duration, click count, and recent exchange pace.
- **Competing explanation (null / pace baseline):** Reply latency is governed by the local exchange pace, coda duration, and each whale's baseline rhythm — not by whether the caller switched click count.

## Pre-registered design (frozen before viewing outcomes)

- **Data:** [S01 Dominica dialogues](../../SOURCES.md#s01-dominica-dialogues) (`sperm-whale-dialogues.csv`, SHA-256 `1856c8bf915cc5ae6f928aaa2036cbbc6ad8840bb6e4f6a96aaeb96953215da2`).
- **Primary development split:** The 7 development dates from [experiments/README.md](../../experiments/README.md#which-recordings-count) (`2014-04-16` through `2015-03-31`). The 6 later dates (`2015-04-01` onward, previously scored in [F04](../failed/dive-state.md)) will be reported separately as a non-unseen check.
- **Eligible opportunities:** In multi-whale recordings (`>= 2` distinct `Whale` labels in `REC`), codas `i` that (a) have a prior coda by the same whale within `30.0 s` (`TsTo_curr - TsTo_prev_same <= 30.0 s`), and (b) are immediately followed by a coda `i+1` from a **different whale** (`Whale_{i+1} != Whale_curr`) with `TsTo_{i+1} > TsTo_curr` and `reply_latency = TsTo_{i+1} - (TsTo_curr + Duration_curr) <= 10.0 s`.
- **Acoustic distinction (at `TsTo_curr + Duration_curr`):** `changed_count = 1` if `nClicks_curr != nClicks_prev_same`, else `0`.
- **Primary metrics and controls:**
  1. Difference in mean reply latency `Delta = mean(dt | changed = 1) - mean(dt | changed = 0)` (expected `< 0`) vs **within-`(REC, Whale_curr)` permutation null** (2,000 permutations).
  2. **Leave-one-date-out cross-validation (LODO-CV)** ridge-regularized linear regression RMSE comparing baseline (`[1, curr_duration, curr_nClicks, prev_gap_in_rec]`) vs `baseline + changed_count`.
  3. **Single-tag-per-date deduplication** and **non-overlapping reply check** (`reply_latency >= 0`).
- **Failure condition:** The hypothesis fails if `Delta >= 0`, if the within-`(REC, Whale_curr)` permutation two-sided `p >= 0.05`, if LODO-CV RMSE does not improve (`RMSE_cue >= RMSE_base`), or if the effect disappears under single-tag-per-date deduplication or reverses on a majority of development dates.
