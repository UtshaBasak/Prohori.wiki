# Anomaly Detection

`--models` adds anomaly detectors to `prohori detect`, `incidents` and `triage` (v0.2.0). They look
for a source address that behaves unlike the others in the same log. The full page, with every
table, is [`docs/ANOMALY.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/ANOMALY.md).

```bash
prohori detect access.log --models
prohori incidents app.jsonl --models
prohori triage auth.log --models -o triage/
```

## How it works

1. Events are grouped by source IP into five-minute windows.
2. Each window gets thirteen behaviour features: sign-in attempts and failures, accounts and paths
   touched, the share of 4xx responses, path entropy, user-agent diversity, new clients, night
   activity and the event rate.
3. Each detector compares the windows of the log with each other:
   - a **robust z-score** (base install), flagging a window with z of at least 10;
   - an **Isolation Forest** (`ml` extra), flagging an anomaly score of at least 0.8.
4. Flagged windows become `low` alerts with `detector_kind: model`, explained with feature names
   and numbers only, and join the incidents. Such incidents say that unusual is not proof of an
   attack.

Nothing is trained in advance and no model file is loaded. A log needs at least 20 windows.

## How well it works

On the simulator's held-out attacks (cut-offs were chosen on the default variants first):

| Detector | Attacks caught | False alerts a run | Caught only by it |
|----------|------:|------:|------:|
| Detection rules | 40/40 | 7.28 | - |
| Robust z-score | 20/40 | 0.05 | 0 |
| Isolation Forest | 17/40 | 0.03 | 0 |

The detectors catch loud attacks (brute force, scanning, injection) with almost no false alerts,
but nothing the rules miss: slow or spread-out attacks look ordinary in a five-minute window from
one address. Their few false alerts come from an address several customers share (a NAT) and from a busy
visitor. These numbers are on the simulator's address model 2 (since step 28c). Use
them as a quiet second signal next to the rules.
