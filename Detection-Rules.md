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
```

## Writing a good rule

1. Use a unique `id`, a clear `title`, a `status` and a `severity`.
2. Tag ATT&CK techniques and tactics.
3. Prefer exact values and `contains` / `startswith` / `endswith` over regular expressions.
4. Exclude known benign sources with a `filter` selection and `and not filter`.
5. List false positives and link a response runbook.
6. Run `prohori rules validate` until it is clean.
