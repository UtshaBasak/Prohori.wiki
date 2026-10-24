# Quick Start

> Only the command-line skeleton exists today. This page grows with every release.

## Available now

```bash
prohori --version     # or: prohori -V
prohori version
prohori --help
python -m prohori --version
```

## Coming in v0.1.0

| Command | Purpose |
|---------|---------|
| `prohori demo` | Generate a simulated attack scenario and run the full flow with a report; no configuration needed |
| `prohori parse FILE` | Parse and normalise logs; print counts and parse errors |
| `prohori detect FILE` | Run detection rules and print alerts |
| `prohori enrich IP...` | Look up indicators with caching |
| `prohori triage FILE` | End to end: parse, detect, enrich, build incidents, write a report |
| `prohori report INCIDENT.json` | Render an incident report as Markdown, HTML or JSON |
| `prohori rules list` / `validate` / `test` | Manage and test detection rules |
| `prohori simulate SCENARIO` | Write simulated, labelled logs |

Later releases add `score` (machine learning), `pipeline up` / `down` / `status`, `explain` and `ask`.
