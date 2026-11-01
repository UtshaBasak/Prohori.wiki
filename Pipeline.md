# Streaming Pipeline

`prohori pipeline` runs Prohori continuously instead of once per file. **Lite mode** chains the
parsers, the rules and the incident builder as consumers in one process, without Docker, and
stores events, alerts, incidents and rejected messages in a DuckDB file. The full page is
[`docs/PIPELINE.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/PIPELINE.md).

> Not released yet: run it from source (`uv sync --extra pipeline`). It ships on PyPI with v0.3.0
> as `pip install "prohori[pipeline]"`.

```bash
prohori pipeline replay logs/web-scanning.log --times 2   # replay twice, then stop
prohori pipeline tail /var/log/auth.log --year 2026       # follow a live log until Ctrl+C
```

State lives in `.prohori/pipeline/` (`--state`), and results go to
`.prohori/pipeline/prohori.duckdb` (`--db`). Rule, parser and enrichment options work as for
`prohori incidents`.

## How it works

```
tail / replay -> raw-logs -> normalise -> events -> detect -> alerts -> incidents -> incidents
                                 |                                                     |
                                 +-> dead-letter            every topic -> DuckDB sink <+
```

- **Normalise** parses each line, using one parser per file.
- **Detect** drops events it has already seen, then runs the same rule engine as
  `prohori detect`.
- **Incidents** waits until a group of alerts can no longer grow, then builds the incident with
  the same builder as `prohori incidents`.
- **The sink** writes each batch in one transaction.

## What you can rely on

- **Same answers as batch.** For every simulator scenario, the stream's incidents equal those of
  `prohori incidents` on the same file. This holds even when the file is replayed twice, and CI
  tests it on Linux and Windows.
- **Nothing lost, nothing doubled.** Delivery is at least once. Every id is a hash of its
  content, and the database ignores ids it already has, so replays, redeliveries and crashes add
  no rows.
- **Bad input is set aside.** A line no parser accepts, or a malformed message, goes to the
  `dead_letters` table with the reason, and is counted.
- **Live logs.** The tailer handles rotation by rename and by truncation, and resumes after a
  restart. On Windows it shares the file, so the writing program can still rotate it. Ctrl+C
  stops cleanly.

## The database

| Table | Holds |
|-------|-------|
| `events` | Every parsed event: time, source, action, outcome, IP, user, HTTP status, full JSON |
| `alerts` | Rule alerts: rule id, severity, time range, title, event count, full JSON |
| `incidents` | Incidents: severity, score, confidence, time range, title, alert count, full JSON |
| `dead_letters` | Rejected messages: stage, topic, key, reason, payload |

```sql
SELECT id, severity, score, title FROM incidents ORDER BY score DESC;
```

## Limits

- Lite mode handles about 2,800 lines a second on a laptop, which suits one host's logs. The
  batch command handles about 14,000.
- Topics are not trimmed. Delete the state directory to start over.
- `--models` (anomaly detection) stays a batch feature.
- Redpanda, PostgreSQL, dbt and a dashboard in Docker come next (v0.3.0).
