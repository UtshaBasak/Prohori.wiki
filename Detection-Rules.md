# Detection Rules

Prohori detects suspicious activity with readable YAML rules. The full reference is
[`docs/RULES.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/RULES.md).

> The format is inspired by [Sigma](https://github.com/SigmaHQ/sigma) but is smaller and adds
> thresholds and sequences. It is not Sigma-compatible.

## A rule in one glance

```yaml
id: PRH-AUTH-001
title: Brute-force sign-in attempts from one IP
status: stable
severity: high
tags: [attack.credential_access, attack.t1110]
logsource: {category: authentication}
detection:
  selection:
    event.action: [auth.signin.failure, ssh.login.failure]
  aggregate:
    group_by: [source.ip]
    window: 5m
    count_gte: 10
  condition: selection and aggregate
falsepositives: [Users behind a shared NAT]
response: runbooks/brute-force.md
```

## Building blocks

| Block | What it does |
|-------|--------------|
| Selections | Named groups of field conditions, such as `http.path\|startswith: /admin` |
| Modifiers | `contains`, `startswith`, `endswith`, `re`, `cidr`, `gt`/`gte`/`lt`/`lte`, `exists`, plus `all` and `cased` |
| Condition | Combines selections with `and`, `or`, `not`, parentheses and `1 of probe_*` |
| `aggregate` | Thresholds per group and time window: a count, distinct values, or a ratio |
| `sequence` | Ordered steps for the same entity, such as many failures followed by a success |

Strings match case-insensitively, `*` and `?` are wildcards, and `null` means the field is
missing. Regular expressions run on RE2, so matching time is linear and no pattern can hang a run.

## Commands

```bash
prohori rules validate path/to/rules/   # every problem with file and line
prohori rules list path/to/rules/       # valid rules with severity and ATT&CK tags
prohori rules test path/to/rules/       # run each rule against its test cases
```

## How rules are evaluated

- Events are processed in one pass, in timestamp order. A configurable lateness lets slightly
  out-of-order events still count; events that arrive too late are dropped and counted.
- Sliding windows cover the last N minutes; tumbling windows cover fixed blocks such as each clock
  minute.
- When a threshold or sequence fires, that group starts again from zero, so one burst gives one
  alert.
- State is bounded: limits on buffered events and tracked groups, with counters when anything is
  evicted.

## Testing a rule

Every rule `<name>.yml` needs a test file `<name>.tests.yml` beside it, with at least one case that
should alert and one that should not. `prohori rules test` fails for a rule without one.

```yaml
rule: PRH-AUTH-001
start: 2026-10-24T13:50:00Z
defaults: {log_source: app-security, event.category: authentication}
cases:
  - name: ten failures within five minutes alert once
    expect: {alerts: 1, entities: [{source.ip: 203.0.113.7}]}
    events:
      - {event.action: auth.signin.failure, source.ip: 203.0.113.7, repeat: 10, every: 20s}
  - name: nine failures do not alert
    expect: {alerts: 0}
    events:
      - {event.action: auth.signin.failure, source.ip: 203.0.113.7, repeat: 9, every: 20s}
  - name: real log lines through a parser
    expect: {alerts: 0}
    log:
      parser: auth_log
      lines:
        - "Oct 24 13:50:02 web01 sshd[1]: Failed password for root from 203.0.113.7 port 1 ssh2"
```

Cases are either a short event timeline (`repeat`, `every`, `after`, `at`) or real log lines run
through a parser. See
[Rule tests in `docs/RULES.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/RULES.md#rule-tests).

## Writing a good rule

1. Use a unique `id`, a clear `title`, a `status` and a `severity`.
2. Tag ATT&CK techniques and tactics.
3. Prefer exact values and `contains` / `startswith` / `endswith` over regular expressions.
4. Exclude known benign sources with a `filter` selection and `and not filter`.
5. List false positives and link a response runbook.
6. Run `prohori rules validate` until it is clean.
7. Write `<name>.tests.yml` with cases that should and should not alert, and run
   `prohori rules test`.
