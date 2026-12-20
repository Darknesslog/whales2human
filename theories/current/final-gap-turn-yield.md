# Does a final-gap slowdown predict a speaker switch?

**Status:** Pre-registered plan (outcomes not yet inspected).  
**Owner:** @Darknesslog

## Question and competing explanations

In [S01](../../SOURCES.md#s01-dominica-dialogues) and [W01](../../discoveries/closing.md), sperm whale codas often lengthen their final inter-click interval near the end of a call. We ask whether a pronounced **final-gap slowdown** predicts that a **different whale** will produce the next coda in the same active exchange (turn-yielding).

- **Hypothesis (turn-yielding cue):** Codas ending with a pronounced final-gap slowdown (`R >= 1.5`) are followed by a speaker switch (`Whale_next != Whale_curr`) more often than codas without a slowdown, even after accounting for the caller's own prior streak, the preceding turn transition, coda length, and recording context.
- **Competing explanation (null / turn-taking baseline):** Speaker switches are driven by each whale's local turn-taking rhythm, streak length, coda duration/length, and shared recording context, not by final-gap lengthening.

## Pre-registered design (frozen before viewing outcomes)

- **Data:** [S01 Dominica dialogues](../../SOURCES.md#s01-dominica-dialogues) (`sperm-whale-dialogues.csv`, SHA-256 `1856c8bf915cc5ae6f928aaa2036cbbc6ad8840bb6e4f6a96aaeb96953215da2`). Only the header and first three rows were inspected to verify the schema; no outcome counts were examined.
- **Primary development split:** The 7 development dates from [experiments/README.md](../../experiments/README.md#which-recordings-count) (`2014-04-16`, `2014-04-24`, `2014-04-29`, `2015-03-02`, `2015-03-19`, `2015-03-26`, `2015-03-31`). The 6 later dates (`2015-04-01` onward) were previously scored in [F04](../failed/dive-state.md) and will only be reported separately as a non-unseen sensitivity check.
- **Acoustic distinction:** For any coda with `nClicks >= 4` and all positive inter-click intervals (`ICI1 .. ICI_{k}`, `k = nClicks - 1`), define the final-gap slowdown ratio:
  `R = ICI_k / median(ICI_1 .. ICI_{k-1})`.
  The binary cue is **slowdown** (`R >= 1.5`) vs **no slowdown** (`R < 1.5`).
- **Prediction time:** End of the current coda (`TsTo_curr + Duration_curr`).
- **Caller and recipient:** `Whale` label of coda `i` (caller) and any other `Whale` label in the same recording `REC` (recipient).
- **Behavior and horizon:** Binary outcome `switch = 1` if the next annotated coda `i+1` in the same `REC` (strictly later onset `TsTo_{i+1} > TsTo_curr` and inter-coda gap `TsTo_{i+1} - (TsTo_curr + Duration_curr) <= 10.0 s`) has `Whale_{i+1} != Whale_curr`; `switch = 0` if `Whale_{i+1} == Whale_curr`.
- **Exclusions and abstentions:**
  - Abstain when no subsequent coda occurs in the same `REC` within `10.0 s` of coda end (missing annotation is not evidence of silence).
  - Abstain in recordings (`REC`) with fewer than 2 distinct `Whale` labels.
  - Abstain when `nClicks < 4` or any `ICI <= 0`.
- **Duplicate-tag safeguard:** Report both all-tag and single-tag-per-date (highest eligible count per date) results, and group cross-validation by recording date.
- **Primary metrics and controls:**
  1. Observed difference in switch rate `Delta = P(switch | R >= 1.5) - P(switch | R < 1.5)` compared against a **within-`(REC, Whale)` permutation null** (2,000 permutations preserving each whale's exact slowdown rate and the exact turn sequence in every recording).
  2. **Leave-one-date-out cross-validation (LODO-CV)** Brier score comparing a logistic baseline (caller's current consecutive streak length, whether the previous coda in the exchange was a switch, `nClicks`, `Duration`) against the same baseline plus the `R >= 1.5` cue.
- **Failure condition:** The hypothesis fails if `Delta <= 0`, if the within-`(REC, Whale)` permutation two-sided `p >= 0.05`, if LODO-CV Brier score does not improve (`Brier_cue >= Brier_base`), or if the effect disappears under single-tag-per-date deduplication or reverses on a majority of development dates.
