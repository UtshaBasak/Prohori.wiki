# For developers

> **Not released yet.** Both come with the next release.

## From Python

```python
import prohori

found = prohori.check_log("access.log")
for incident in found.incidents:
    print(incident.severity.value, incident.title)
```

Six functions: `check_log`, `read_log`, `load_rules`, `find_alerts`, `look_up` and `make_report`. They keep their meaning
until the next major version. Everything else in the package is internal.

## In a GitHub workflow

```yaml
- uses: UtshaBasak/Prohori@v2.0.0
  with:
    logs: logs/*.log
```

It writes a table into the summary, keeps the reports, and stops the job when something serious is found. It needs no
token and sends nothing.

Prohori is free for personal and other noncommercial use.
