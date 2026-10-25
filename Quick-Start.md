# Quick Start

> Prohori is pre-alpha. Log parsing works today; detection, enrichment, incidents and reports
> are being added release by release.

## Set up

```bash
git clone https://github.com/UtshaBasak/Prohori.git
cd Prohori
uv sync
```

## Parse logs

```bash
uv run prohori parse samples/logs/auth.log                  # format detected, table output
uv run prohori parse samples/logs/access.log --format json  # one event per line (JSON Lines)
uv run prohori parse samples/logs/app-security.jsonl
cat samples/logs/auth.log | uv run prohori parse - --year 2026
uv run prohori parse samples/logs/payments.jsonl --parser generic_json \
    --mapping samples/mappings/payments.yaml
```

The table output shows the first events and a summary: how many lines were parsed, skipped
(well-formed but not relevant) or malformed, with examples of the errors. With `--format json`,
events go to standard output and the summary to standard error, so you can pipe the events into
other tools.

Exit codes: `0` success, `1` every line failed to parse, `2` invalid usage or input.

See [[Parsers]] for the supported formats and options.

## Other commands

```bash
uv run prohori --version
uv run prohori --help
```

## Coming in v0.1.0

| Command | Purpose |
|---------|---------|
| `prohori demo` | Generate a simulated attack scenario and run the full flow with a report; no configuration needed |
| `prohori detect FILE` | Run detection rules and print alerts |
| `prohori enrich IP...` | Look up indicators with caching |
| `prohori triage FILE` | End to end: parse, detect, enrich, build incidents, write a report |
| `prohori report INCIDENT.json` | Render an incident report as Markdown, HTML or JSON |
| `prohori rules list` / `validate` / `test` | Manage and test detection rules |
| `prohori simulate SCENARIO` | Write simulated, labelled logs |

Later releases add `score` (machine learning), `pipeline up` / `down` / `status`, `explain` and `ask`.
