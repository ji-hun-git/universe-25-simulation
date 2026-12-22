# Detector validation summary

This page summarises how the evaluation-only play detectors are built and validated. It uses only
public files in this repository: `scripts/validate_detectors.py`,
`src/universe25/metrics/detectors.py`, `src/universe25/metrics/synthetic_traces.py`,
`docs/PHASE4_DESIGN.md` (section 2) and `tests/`. It is written as a methods outline: what is
measured, against what ground truth, with which preregistered thresholds, and what a negative
result means.

## 1. What the detectors are

- The detectors implement Burghardt's (2005) five criteria for recognising play. They are computed
  after the fact from decision traces, and no policy or learner may read them
  (`metrics/detectors.py`; the audit is in `tests/test_detectors.py`).
- The output is a **vector** of five criterion statistics, each with a surrogate z-score and a
  decision flag. It is not collapsed into one score. Every output key ends in `_unvalidated`.
- Two episode kinds are scored separately: **object** episodes (object-contact actions) and
  **locomotor** episodes (high-displacement locomotion). Episodes are cut with a gap criterion from
  the inter-event gaps: a maximum-likelihood comparison of one geometric process with a mixture of
  two (Sibly, Nott & Fletcher 1990; Slater & Lester 1982).

| Criterion (Burghardt 2005) | Main statistic | Surrogate null | Target synthetic negative |
|---|---|---|---|
| 1 not fully functional | `nf_index`: episodes without survival-drive relief that do not end at a resource or nest | circular shift within individual | `serious` |
| 2 spontaneous | `onset_trigger_free`: share of onsets without an exogenous trigger | circular shift of the trigger series | `triggered` |
| 3 structurally different | `seq_struct_reversal_diff`: approach-withdraw reversal fraction above serious runs | label permutation over sequences | `serious` |
| 4 repeated, not rigid | `rep_rigid_loop_frac` (rigid-loop share) and `rep_exposure_slope` | (decision rules on the statistics) | `rigid_loop`, `novelty` |
| 5 relaxed field | `gate_relaxed_z`: onsets concentrated in relaxed states | circular shift of the relaxed flag | `stressed` |

The exact decision rules and thresholds for each criterion are in `docs/PHASE4_DESIGN.md`, section 2,
and in the module docstring of `metrics/detectors.py`.

## 2. Synthetic validation classes

`metrics/synthetic_traces.py` builds colonies with known ground truth:

- `all_criteria`: built to meet all five criteria (the positive class).
- `serious`, `rigid_loop`, `novelty`, `triggered`, `stressed`: each built to violate one criterion
  (or one part of criterion 4).
- `random_walk`: a matched-speed random policy, the negative for the form test of criteria 3 and 4.
- `forced_gating`: free-time onsets at a constant rate with reflex-forced spells, the hard negative
  for criterion 5 (added in v8).
- Sub-step classes `all_criteria_k12`, `triggered_k12`, `all_criteria_mobile_k12` and
  `triggered_mobile_k12`: the same classes with 12 sub-steps per decision, with and without movement
  between cells (added for v4 and v5).

## 3. Preregistered pass rule

Written before the first run on test seeds (`scripts/validate_detectors.py`, docstring and
constants `AUC_MIN, TPR_MIN, FPR_MAX = 0.80, 0.80, 0.10`):

- **AUC ≥ 0.80** of the statistic between `all_criteria` and the target negative class;
- **TPR ≥ 0.80**: the decision flag is set on at least 80 % of `all_criteria` colonies;
- **FPR ≤ 0.10**: the flag is set on at most 10 % of the target negative colonies.

NaN statistics count as the least play-like value. A colony with too few episodes of a kind is
flagged False. Each rule version is tested on a fresh seed split that was never used before
(v1 seeds 10,000 + …, up to v9 seeds 90,000 + …; development used seeds 100–106). The default run
is 30 colonies per class, 30 individuals, 20 days and 1,000 surrogates.

## 4. Version history, as recorded in `docs/PHASE4_DESIGN.md`

| Version | Change | Recorded synthetic result |
|---|---|---|
| v1 | first preregistered rules | 11 of 12 checks pass; object criterion 3 fails (AUC 0.58, FPR 0.77 on `serious`) |
| v2 | form statistics use only the episode's own event decisions | 12 of 12 pass, but the episode falsifier failed later on memoryless events |
| v3 | maximum-likelihood gap criterion | 12 of 12 pass |
| v4 | phase-preserving surrogate shifts, serious-template minimum support, trigger window in decisions | 14 of 14 pass |
| v5 | criterion 2 counts exogenous triggers only | 16 of 16 pass |
| v6 | criteria 3 and 4 need form beyond a within-episode order shuffle | 18 of 18 pass |
| v7 | form-test null is an even-mix replay with the simulator's mechanics | 18 of 18 pass |
| v8 | criterion 5 on eligible rows, contact re-gating, fixed locomotor threshold | 19 of 20 pass; not adopted (locomotor criterion 3 vs `random_walk`: FPR 0.13) |
| v9 | v8 without the fixed locomotor threshold | 20 of 20 pass; frozen rule set |

The result files named in the design document (`_output/detector_validation*.json`) are not
committed to this repository, so the table repeats what the public design document records.

## 5. Surrogate controls and negative controls

- **Surrogates** (`docs/PHASE4_DESIGN.md`, validation plan item 2): circular shifts for criteria 1, 2
  and 5, label permutations for criterion 3, and, for the form test, replays of an even mix of the
  action family. Each statistic is reported as z against 1,000 surrogates.
- **Simulator negative controls** (`scripts/negcontrol_v6.py`, `negcontrol_v7.py`,
  `negcontrol_v8.py`): random-initialised networks, which should not meet the form criteria. The
  design document records 0 of 18 windows per kind for v6 and v7, and 0 of 30 for v9.
- **Diagnostic, not a pass criterion**: the v4 trigger set on the mobile classes, which shows the
  false trigger-locking that v5 removed.

## 6. Negative-result methodology

- A criterion flag is a statement about a measured property, not a claim that play occurred. The
  design document states that no reading so far gives evidence of play either way, and that an
  episode rate is a rate of candidate behaviour, not of play.
- Failed versions stay on record (v1, v8) and are not overwritten. Each fix is tested on a new
  seed split.
- Limits are recorded before or with the results. Examples: the synthetic classes and the
  detectors come from the same hand, so passing shows the detectors compute what the criteria say,
  not that they recognise real play; the form test detects approach-withdraw alternation only; the
  locomotor threshold depends on the trace's own serious moves.

## 7. Re-run in this change

`scripts/validate_detectors.py` was re-run on 2026-12-22 with its defaults (30 colonies per
class, 30 individuals, 20 days, 1,000 surrogates, seed base 90,000), on Python 3.12.15 with NumPy
2.5.5 and SciPy 1.18.1. It scored 360 colonies in 712 s. The output was written outside the
repository. **Result: all 20 preregistered checks pass.**

| Episode kind | Criterion | Negative class | AUC | TPR | FPR | Result |
|---|---|---|---:|---:|---:|---|
| object | c1 not functional | `serious` | 1.000 | 1.00 | 0.00 | PASS |
| object | c2 spontaneous | `triggered` | 1.000 | 0.97 | 0.00 | PASS |
| object | c3 structurally different | `serious` | 1.000 | 0.97 | 0.00 | PASS |
| object | c4 repeated, not rigid (rigid loops) | `rigid_loop` | 1.000 | 0.97 | 0.00 | PASS |
| object | c4 repeated, not rigid (exposure slope) | `novelty` | 1.000 | 0.97 | 0.00 | PASS |
| object | c5 relaxed field | `stressed` | 1.000 | 1.00 | 0.00 | PASS |
| object | c2 spontaneous, K = 12 | `triggered_k12` | 1.000 | 1.00 | 0.00 | PASS |
| object | c2 spontaneous, mobile K = 12 | `triggered_mobile_k12` | 1.000 | 1.00 | 0.00 | PASS |
| object | c5 relaxed field, forced gating | `forced_gating` | 1.000 | 1.00 | 0.03 | PASS |
| locomotor | c1 not functional | `serious` | 1.000 | 1.00 | 0.00 | PASS |
| locomotor | c2 spontaneous | `triggered` | 1.000 | 1.00 | 0.00 | PASS |
| locomotor | c3 structurally different | `serious` | 1.000 | 1.00 | 0.00 | PASS |
| locomotor | c4 repeated, not rigid (rigid loops) | `rigid_loop` | 1.000 | 1.00 | 0.00 | PASS |
| locomotor | c4 repeated, not rigid (exposure slope) | `novelty` | 1.000 | 1.00 | 0.00 | PASS |
| locomotor | c5 relaxed field | `stressed` | 1.000 | 1.00 | 0.00 | PASS |
| locomotor | c2 spontaneous, K = 12 | `triggered_k12` | 1.000 | 1.00 | 0.00 | PASS |
| locomotor | c2 spontaneous, mobile K = 12 | `triggered_mobile_k12` | 1.000 | 1.00 | 0.00 | PASS |
| locomotor | c3 form beyond chance | `random_walk` | 0.998 | 1.00 | 0.07 | PASS |
| locomotor | c4 form beyond chance | `random_walk` | 0.998 | 1.00 | 0.07 | PASS |
| locomotor | c5 relaxed field, forced gating | `forced_gating` | 1.000 | 1.00 | 0.00 | PASS |

The re-run matches the v9 result recorded in `docs/PHASE4_DESIGN.md`: 20 of 20 checks, every AUC at
least 0.998, `forced_gating` criterion 5 FPR 0.03 (object) and 0.00 (locomotor), and `random_walk`
locomotor form test FPR 0.07. The re-run uses the same seed split as the recorded v9 test, so it is
a reproducibility check, not a new validation on fresh seeds.

Share of colonies meeting all five criteria: `all_criteria` 0.93 (object) and 1.00 (locomotor);
every other class 0.00, except `forced_gating` object episodes at 0.03.

Diagnostic (not a pass criterion), criterion 2 with the v4 trigger set on the mobile classes:
object AUC 0.588, spontaneous on `all_criteria_mobile_k12` 0.00; locomotor AUC 1.000, spontaneous
on `all_criteria_mobile_k12` 1.00. This reproduces the recorded false locking of object onsets
under v4.

## Reproduce

```
python scripts/validate_detectors.py            # defaults: 30 colonies per class, 1,000 surrogates
python tests/run_tests.py --tier fast
```
