# Quick Start

> Prohori is pre-alpha. Log parsing and rule-based detection work today; enrichment, incidents
> and reports are being added release by release.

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

## Detect attacks

```bash
uv run prohori detect samples/logs/auth.log                     # brute-force alert
uv run prohori detect samples/logs/access.log                   # probes and injection attempts
uv run prohori detect samples/logs/app-security.jsonl --format json > alerts.jsonl
uv run prohori detect my.log --rules my-rules/                  # add your own rules
uv run prohori rules list                                       # the 14 built-in rules
```

`prohori detect` parses the file and runs the built-in detection rules (plus any `--rules`). It
prints a table of alerts and a summary, or one alert per line with `--format json`.

Exit codes: `0` no alerts, `3` alerts found (this is a result, not a failure; use `--exit-zero` to
get `0`), `1` unreadable input or an invalid rule file, `2` invalid usage.

See [[Detection Rules]] for the rules and how to write your own.

## Other commands

```bash
uv run prohori --version
uv run prohori --help
```

## Coming in v0.1.0

| Command | Purpose |
|---------|---------|
| `prohori demo` | Generate a simulated attack scenario and run the full flow with a report; no configuration needed |
| `prohori enrich IP...` | Look up indicators with caching |
| `prohori triage FILE` | End to end: parse, detect, enrich, build incidents, write a report |
| `prohori report INCIDENT.json` | Render an incident report as Markdown, HTML or JSON |
| `prohori simulate SCENARIO` | Write simulated, labelled logs |

Later releases add `score` (machine learning), `pipeline up` / `down` / `status`, `explain` and `ask`.
