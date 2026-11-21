# Model Card

Prohori's first flow detectors (v0.2.0, in progress): gradient boosting, trained on labelled
flows, and an Isolation Forest trained on benign flows only. Both are trained and tested on
UNSW-NB15 and the improved CIC-IDS-2017 after the leakage controls described on [[Datasets]].
The full card, with every table, is
[`docs/MODEL_CARD.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/MODEL_CARD.md).

## How the models are judged

- A threshold is chosen on the **validation** split for a 1 % or 0.1 % false-positive rate, then
  frozen. The test split is scored once per seed. Since 1.1 validation is made of **time
  blocks** the training data does not touch, and every run measures how well three ways of
  choosing thresholds hold on test (the calibration study).
- Reported: PR-AUC, the false-positive rate actually reached on test, recall, false alerts per
  10,000 flows and recall per attack class with its number of test flows. Mean and standard
  deviation over seeds 0, 1 and 2. Never accuracy.

## What the results say

| | UNSW-NB15 | CIC-IDS-2017 |
|--|-----------|--------------|
| Gradient boosting, PR-AUC | 0.95 | 0.999 |
| Gradient boosting, recall at the 1 % threshold | 69 % | 99.98 % |
| Gradient boosting, recall at the 0.1 % threshold | about 25 % | 99.92 % |
| Isolation Forest, recall at the 1 % threshold | under 5 % | under 1 % |

- On UNSW-NB15 the 1 % threshold now holds on the test file (0.91 %). In 1.0, with validation
  rows drawn at random, it gave **4.5 %**, and recall looked higher (82 %) because of it.
  Thresholds must still be re-checked on the traffic a model is used on.
- Gradient boosting misses most `Fuzzers` and `Analysis` flows on UNSW-NB15.
- CIC-IDS-2017's near-perfect scores reflect a lab week with a few scripted attack tools, not
  readiness for a real network.
- Without the leakage controls the same pipeline reports a PR-AUC of 0.988 instead of 0.950 on
  UNSW-NB15.

## Do they work on another network?

Not usefully. The cross-dataset test trains on one dataset's twelve shared features (a lossy mapping:
durations, packet and byte counts, sizes, inter-arrival times, rates and protocol) and scores
the other:

| Trained on → tested on | ROC-AUC, same dataset | ROC-AUC, other dataset | PR-AUC (chance), other dataset | Benign flows flagged at the 1 % threshold |
|------------------------|------:|------:|------:|------:|
| UNSW-NB15 → CIC-IDS-2017 | 0.95 | 0.64 | 0.33 (0.16) | 42 % |
| CIC-IDS-2017 → UNSW-NB15 | 1.00 | 0.59 | 0.40 (0.33) | 61 % |

A flow model trained on one lab's traffic learns that lab: train it and set its threshold on the
network it will watch.

## Can the gap be closed without target labels?

A pre-registered study (ADR-0041; questions, methods, settings and decision rule pushed before
any run) tried six low-compute methods using only unlabelled target flows, and 10, 50 and 100
labelled target flows as an upper bound, in both directions over three seeds:

| Arm | UNSW-NB15 → CIC-IDS-2017 | CIC-IDS-2017 → UNSW-NB15 |
|-----|------:|------:|
| Baseline | 0.636 | 0.590 |
| Per-domain quantile map (helps in both directions) | 0.824 | 0.624 |
| Importance weighting (one direction only) | 0.549 | 0.638 |
| CORAL | 0.511 | 0.576 |
| 10 labelled target flows | 0.810 | 0.626 |
| 100 labelled target flows | 0.966 | 0.758 |
| Trained on the target (reference) | 1.000 | 0.950 |

Target-test ROC-AUC, means over seeds 0-2. Only the per-domain quantile map helps in both
directions, and even then the frozen threshold flags 22 to 30 % of benign flows. A domain
classifier tells the datasets apart perfectly, so importance weighting has almost nothing to
work with. Labelling a hundred flows of the target network beats every unsupervised method.
Full tables:
[model card](https://github.com/UtshaBasak/Prohori/blob/main/docs/MODEL_CARD.md#cross-dataset-study).

## Score your own flows

```bash
prohori score flows.csv --model cicids2017/hgb-seed0
```

`prohori score` (needs the `ml` extra) reads a CSV in the layout the model was trained on
(CICFlowMeter output for a CIC-IDS-2017 model), scores it in chunks and lists the flagged flows
with their addresses and a summary. It exits with `3` when flows are flagged. See
[`docs/CLI.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/CLI.md#prohori-score).

## Reproduce

```bash
uv run python -m prohori.ml.train --dataset unsw-nb15 --seeds 0 1 2
uv run python -m prohori.ml.train --dataset cicids2017 --seeds 0 1 2
uv run python -m prohori.ml.transfer --seeds 0 1 2
uv run python scripts/generate_results_table.py
```

Saved models go to the git-ignored `models/` directory as **skops** files (since 1.1), read
without pickle into an explicit list of types. Loading checks the SHA-256 against the JSON file
next to the model (and `prohori score --sha256 HASH` when the model came from elsewhere) and
refuses a model made with other library versions unless `--allow-version-mismatch`. 1.0 pickle
models still load, through an allowlist. Load only models you trained yourself or got from
someone you trust.
