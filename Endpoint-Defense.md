# Endpoint Defense

Prohori is growing into a real-time defender for your own Windows PC: it will watch processes,
files, the network and devices, and contain a threat early enough to keep its blast radius
small. It adds to Windows Security; Microsoft Defender stays on.

> **Status:** design and policy only. Prohori can check a policy file and show what it would
> decide for an alert. Nothing watches or acts on your PC yet; the sensors, the response engine
> and the service arrive in v1.3.0 to v1.7.0.

## Safety first

- **Observe first.** Every mode defaults to `observe` (alerts only). `ask` (Prohori proposes,
  you approve) and `enforce` (Prohori acts, then tells you) are turned on per playbook, under a
  global ceiling.
- **Never-touch list.** Windows' critical processes, Microsoft Defender and Prohori itself are
  never acted on. The list is built in; no policy can change it.
- **Everything can be undone.** Suspend rather than kill, disable rather than delete,
  quarantine by moving, firewall rules that expire.
- **Recovery works without Prohori**, by hand or with a plain PowerShell script.

## The policy file

```yaml
version: 1
mode: observe                 # global ceiling: observe | ask | enforce
playbooks:
  - id: credential-theft
    when: {rule: 'PRH-PROC-*', severity: '>=high'}
    do: [suspend_process, block_process_network]
    mode: ask
    ttl: 30m
```

```bash
uv run prohori policy validate samples/policy.yml
uv run prohori policy explain samples/alerts/endpoint-alerts.jsonl --policy samples/policy.yml
```

`explain` shows, for each alert, which playbook would fire, at which mode, which actions, and
why. It never acts.

## Built so far

- **Endpoint event fields:** `file.entropy`, `device.*` and `power.state` ([[Event Schema]]).
- **A fake PC for tests (`FakeOS`):** every endpoint feature is tested on an in-memory Windows
  machine, never on a real one.
- **A low-latency path:** endpoint events are checked by the rules the moment they arrive, and
  each alert gets its policy decision at once. Prohori's own share of the time from event to
  decision is about a quarter of a millisecond at the 95th percentile, measured with every
  built-in rule loaded. The target is 50 ms.
- **Scenarios:** scripted attacks replayed on the fake PC, with the alerts and decisions they
  should lead to.
- **A tamper-evident audit log:** every alert and decision can be recorded so that any
  changed, removed, reordered or cut-off record is caught (`prohori audit verify`, which names
  the first broken record). It survives crashes and can keep a copy of its checkpoints on a
  second drive. Its signing key is kept in Windows Credential Manager.
- **A response engine, with a Windows backend tested on GitHub's Windows machines:** every policy action can be
  carried out and undone. Each action is checked again on the live machine, written to the
  audit log before it runs, and undone at the next start if Prohori stopped part-way. Network
  blocks and isolation end by themselves; more than 10 automatic actions a minute make Prohori
  ask first. `prohori respond list` shows what is in effect; `prohori respond undo` and
  `release --all` undo actions, and `prohori-recover.ps1` (plain PowerShell, no Python) undoes
  them without Prohori. Nothing starts the engine on your PC until the service (step 45).

Details: the threat coverage table, safety rules R1 to R12, speed targets, the full policy
format and recovery are in
[docs/ENDPOINT.md](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md).
