# Detection Rules

Prohori detects suspicious activity with readable YAML rules. The full reference is
[`docs/RULES.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/RULES.md).

> The format is inspired by [Sigma](https://github.com/SigmaHQ/sigma) but is smaller and adds
> thresholds and sequences. It is not Sigma-compatible, but from 1.2 `prohori rules import-sigma`
> converts Sigma rules (see [Importing Sigma rules](#importing-sigma-rules-from-12)).

## Built-in rules

| Id | Severity | Detects |
|----|----------|---------|
| PRH-AUTH-001 | high | 10+ failed sign-ins (app or SSH) from one IP in 5 minutes |
| PRH-AUTH-002 | high | Failed sign-ins to 5+ different accounts from one IP in 10 minutes (spraying, credential stuffing) |
| PRH-AUTH-003 | critical | 5+ failures then a successful sign-in from the same IP within 15 minutes |
| PRH-AUTH-004 | high | 3+ different accounts locked out within 15 minutes |
| PRH-AUTH-005 | high | One account failing to sign in from 4+ different addresses in an hour (from 1.1) |
| PRH-AUTH-006 | high | 20+ failed sign-ins for one account in 24 hours: slow guessing (from 1.1) |
| PRH-AUTH-007 | medium | 26+ different accounts failing from one network (a /24 or /48) in an hour (from 1.1) |
| PRH-AUTH-008 | high | 38+ accounts failing from 38+ addresses in one log in an hour: credential stuffing (from 1.1) |
| PRH-AUTH-009 | medium | Unknown accounts tried from 10+ addresses in an hour (experimental, from 1.1) |
| PRH-AUTH-010 | critical | 14+ failures for one account, from any addresses, then a successful sign-in (from 1.1) |
| PRH-SESS-001 | high | A refresh token used twice (probably stolen) |
| PRH-ACCT-001 | high | Password, payout number or two-step setting changed within 30 minutes of a sign-in |
| PRH-AUTHZ-001 | medium | Access refused to 5+ different paths from one IP in 10 minutes |
| PRH-ABUSE-001 | medium | 20+ rate-limit rejections or failed bot checks from one IP in 5 minutes |
| PRH-ADMIN-001 | high | An admin role granted |
| PRH-ADMIN-002 | medium | Any admin action between 22:00 and 07:00 Dhaka time (copy and adjust for other sites) |
| PRH-WEB-001 | medium | 403/404 responses for 10+ different paths from one IP in 5 minutes |
| PRH-WEB-002 | medium | 3+ requests with SQL injection, path traversal or script-injection text in 10 minutes |
| PRH-WEB-003 | medium | 30+ requests a minute with a scanning-tool or empty user agent |
| PRH-WEB-004 | medium | Probes for `/.env`, `/.git/`, `/wp-login.php`, `/phpmyadmin` and similar |
| PRH-SSH-001 | high | 5+ SSH attempts for nonexistent users or MaxAuthTries disconnects in 10 minutes |
| PRH-IDS-001 to 003 | high / medium / low | A Suricata alert of severity 1, 2, or 3 and above, passed through (experimental, from 1.2) |
| PRH-NET-001 | medium | Unestablished TCP connections to 25+ different ports from one address in 5 minutes: a port scan (experimental, from 1.2) |
| PRH-NET-002 | medium | One outbound connection that sent 500 MB or more (experimental, from 1.2) |
| PRH-NET-003 | low | One outbound connection open for 8 hours or more (experimental, from 1.2) |
| PRH-NET-004 | medium | A program nobody vouches for waits for calls from the network (experimental, from 1.10) |
| PRH-WIN-001 | high | 10+ failed Windows sign-ins (4625) from one source in 5 minutes (from 1.2) |
| PRH-WIN-002 | high | Failed Windows sign-ins for 5+ accounts from one source in 10 minutes (from 1.2) |
| PRH-WIN-003 | critical | 5+ failed Windows sign-ins, then a successful one from the same source, within 15 minutes (from 1.2) |
| PRH-WIN-004 | high | An account added to Administrators, Domain, Schema or Enterprise Admins, matched by SID (from 1.2) |
| PRH-WIN-005 | high | The Windows Security log cleared (experimental, from 1.2) |
| PRH-WIN-006 | high | 3+ Windows accounts locked out in 15 minutes (experimental, from 1.2) |
| PRH-WIN-007 | high | Microsoft Defender's real-time protection turned off (event 5001, from 1.3) |
| PRH-WIN-008 | high | A high-risk Windows protection switched off, found by the service's daily checkup (experimental, from 1.3) |
| PRH-WIN-009 | medium | A Windows protection weakened, found by the daily checkup (experimental, from 1.3) |
| PRH-WIN-010 | high | Prohori's own audit log no longer verifies (experimental, from 1.3) |
| PRH-WIN-011 | high | An AI agent's instruction or settings file tampered with: Prohori's hook removed, settings broken, or hidden instructions (experimental, from 1.4) |
| PRH-WIN-012 | high | An MCP server suspended by Prohori's proxy: its tools changed after they were pinned, or its descriptions carry hidden instructions (experimental, from 1.4) |
| PRH-WIN-013 | high | One AI agent's processes (the agent and every program it started) deleted 100 files within a minute (experimental, from 1.4) |
| PRH-WIN-014 | high | One AI agent's processes wrote or deleted a file in a key or credential folder (`.ssh`, `.aws`, ...) or a Startup folder (experimental, from 1.4) |
| PRH-WIN-015 | medium | One AI agent's processes deleted a file, or created a program or script, outside the agent's project folder (experimental, from 1.4) |
| PRH-WIN-016 | medium | One AI agent's processes looked up or connected to a host off the agent's network allow-list (experimental, from 1.4) |
| PRH-WIN-017 | medium | A browser extension can do clearly more than before, comes from elsewhere, or is new and could do much harm (experimental, from 1.5) |
| PRH-WIN-018 | medium | A program marked as downloaded, without a signature Windows trusts, was started for the first time (experimental, from 1.5) |
| PRH-WIN-019 | low | A program nobody vouches for was started for the first time (experimental, from 1.6) |
| PRH-WIN-020 | high | A program pretends to be a part of Windows (experimental, from 1.6) |
| PRH-WIN-021 | high | Something odd was set to start by itself (experimental, from 1.6) |
| PRH-WIN-022 | medium | A setting that decides where your browser goes was changed (experimental, from 1.6) |
| PRH-WIN-023 | high | An account became an administrator of this PC (experimental, from 1.9) |
| PRH-WIN-024 | high | Microsoft Defender found malware on this PC (experimental, from 1.10) |
| PRH-WIN-025 | medium | Remote Desktop was switched on (experimental, from 1.10) |
| PRH-WIN-026 | medium | A new account was made on this PC (experimental, from 1.10) |
| PRH-WIN-027 | medium | A program for remote access runs here for the first time (experimental, from 1.10) |
| PRH-WIN-028 | high | A command that hides or fetches something was put into the Run window (experimental, from 1.10) |
| PRH-PROC-001 | high | PowerShell started with an encoded command (from 1.2) |
| PRH-PROC-002 | high | Word, Excel, Outlook or a browser starting a shell or script host (from 1.2) |
| PRH-PROC-003 | medium | A new Windows service (from 1.2) |
| PRH-PROC-004 | critical | lsass memory read by an unusual process, or the SAM hive saved (from 1.2) |
| PRH-EXEC-001 | high | A document reader, mail or chat program started a script (experimental, from 1.6) |
| PRH-EXEC-002 | high | A Windows tool was used to download a file (experimental, from 1.6) |
| PRH-EXEC-003 | high | A Windows tool ran code from the internet or from its command line (experimental, from 1.6) |
| PRH-EXEC-004 | high | A server program or Windows management started a shell (experimental, from 1.6) |
| PRH-EXEC-005 | medium | A command line saved a program from the internet in a temporary folder (experimental, from 1.6) |
| PRH-EXEC-006 | high | PowerShell started hidden with an encoded command, or to run code from the internet (experimental, from 1.6) |
| PRH-EXEC-007 | high | PowerShell command line written to hide what it does (experimental, from 1.6) |
| PRH-EXEC-008 | high | A PowerShell script ran code straight from the internet (experimental, from 1.6) |
| PRH-EXEC-009 | medium | A PowerShell script was written to hide what it does (experimental, from 1.6) |
| PRH-EXEC-010 | high | A PowerShell script loaded a program into memory (experimental, from 1.6) |
| PRH-EXEC-011 | high | A PowerShell script tampered with Windows' protection (experimental, from 1.6) |
| PRH-PRIV-001 | high | A user's program started another one as SYSTEM (experimental, from 1.6) |
| PRH-PRIV-002 | high | Windows' administrator prompt was bypassed or prepared to be (experimental, from 1.6) |
| PRH-INJ-001 | high | A program ran its code inside another program (experimental, from 1.6) |
| PRH-INJ-002 | high | A program loaded a library that may have been put under it (experimental, from 1.10) |
| PRH-DRV-001 | high | Windows loaded a driver without a valid signature (experimental, from 1.6) |
| PRH-DRV-002 | high | A driver nobody vouches for was added to this PC (experimental, from 1.7) |
| PRH-DRV-003 | medium | A driver you had is now signed by somebody new (experimental, from 1.7) |
| PRH-DRV-004 | low | The first driver of a maker new to this PC (experimental, from 1.7) |
| PRH-RANSOM-001 | critical | Windows' own backups or repair tools were being destroyed (experimental, from 1.6) |
| PRH-RANSOM-002 | critical | A program changed or deleted a decoy file (experimental, from 1.6) |
| PRH-RANSOM-003 | high | One program deleted many documents and pictures (experimental, from 1.6) |
| PRH-RANSOM-004 | high | Most of your protected files changed or vanished at once (experimental, from 1.6) |
| PRH-RANSOM-005 | critical | A program replaces documents by unreadable files (experimental, from 1.9) |
| PRH-RANSOM-006 | high | All of Windows' shadow copies vanished at once (experimental, from 1.9) |
| PRH-RANSOM-007 | critical | Many documents were made unreadable and renamed (experimental, from 1.10) |
| PRH-SPREAD-001 | high | One program connected to several computers of your network (experimental, from 1.6) |
| PRH-SPREAD-002 | medium | One program connected to many ports of one computer (experimental, from 1.6) |
| PRH-SPREAD-003 | medium | A program or script was written to another computer or as an automatic start of a drive (experimental, from 1.6) |
| PRH-SPREAD-004 | medium | Another computer tried many ports of this PC (experimental, from 1.6) |
| PRH-SPREAD-005 | medium | Many computers tried to reach this PC at once (experimental, from 1.6) |
| PRH-SPREAD-006 | medium | A program was started from a stick or a disk image (experimental, from 1.10) |
| PRH-SPREAD-007 | high | A program puts programs onto a stick (experimental, from 1.10) |
| PRH-SPREAD-008 | medium | One computer opened very many connections to a service of this PC (experimental, from 1.10) |
| PRH-C2-001 | high | A program nobody vouches for reports to the same address at regular times (experimental, from 1.6) |
| PRH-C2-002 | high | A program that mines cryptocurrency was started or looked up its pool (experimental, from 1.6) |
| PRH-C2-003 | high | One program looked up many names that do not exist (experimental, from 1.6) |
| PRH-C2-004 | medium | One program opened a flood of connections to one address (experimental, from 1.6) |
| PRH-C2-005 | high | A program nobody vouches for reached an address on a blocklist (experimental, from 1.10) |
| PRH-C2-006 | medium | A program reached an address on a blocklist (experimental, from 1.10) |
| PRH-C2-007 | high | A program nobody vouches for looked up names a machine made up (experimental, from 1.10) |
| PRH-LIMIT-001 | medium | A program used more of the PC than your policy allows (experimental, from 1.6) |
| PRH-SPY-001 | high | A program that is not the browser read its saved passwords or sign-ins (experimental, from 1.7) |
| PRH-SPY-002 | medium | A program from an open folder read your key files (experimental, from 1.7) |
| PRH-SPY-003 | high | A program nobody vouches for used your camera or microphone (experimental, from 1.7) |
| PRH-SPY-004 | low | A program used your camera or microphone for the first time (experimental, from 1.7) |
| PRH-SPY-005 | high | A program opened a file with false passwords or keys (experimental, from 1.9) |
| PRH-SPY-006 | high | A program may read the memory of your browser (experimental, from 1.10) |
| PRH-SPY-007 | high | A program nobody vouches for follows your keyboard (experimental, from 1.10) |
| PRH-LAN-001 | high | Your router suddenly answers from other hardware (experimental, from 1.7) |
| PRH-LAN-002 | high | A Wi-Fi you know is protected less than before (experimental, from 1.7) |
| PRH-LAN-003 | medium | A certificate authority was added to those your PC trusts (experimental, from 1.7) |
| PRH-LAN-004 | low | You are in a Wi-Fi without a password (experimental, from 1.10) |
| PRH-LAN-005 | low | A certificate authority your PC trusted was removed (experimental, from 1.10) |
| PRH-BOOT-001 | high | Another program than Windows' own started this PC (experimental, from 1.7) |
| PRH-BOOT-002 | high | A program nobody vouches for lies where the PC starts from (experimental, from 1.7) |
| PRH-BOOT-003 | high | The PC's firmware changed without an update (experimental, from 1.7) |
| PRH-BOOT-004 | low | The firmware was updated, or a new card takes part in the start (experimental, from 1.7) |
| PRH-DEV-001 | medium | A keyboard this PC has never seen was plugged in (experimental, from 1.7) |
| PRH-DEV-002 | high | A card was added while the screen was locked (experimental, from 1.7) |
| PRH-DEV-003 | low | A device was used with this PC for the first time (experimental, from 1.7) |
| PRH-FILE-001 | medium | A file you watch was changed (experimental, from 1.10) |
| PRH-STORY-001 | critical | Several different signs of an attack belong together (experimental, from 1.8) |
| PRH-SELF-002 | high | So many events came at once that Prohori missed some (experimental, from 1.8) |
| PRH-SELF-003 | high | A log that Prohori reads fell silent (experimental, from 1.8) |
| PRH-SELF-004 | medium | Prohori's policy lets more through than before (experimental, from 1.8) |
| PRH-SELF-005 | high | Prohori was ended while the PC ran on (experimental, from 1.8) |
| PRH-LNX-001 | high | A server program of Linux started a shell (experimental, from 1.8) |
| PRH-LNX-002 | medium | A script from the internet went straight into a Linux shell (experimental, from 1.8) |
| PRH-LNX-003 | high | A Linux shell was connected to another computer (experimental, from 1.8) |
| PRH-LNX-004 | high | A program started from memory or a hidden folder on Linux (experimental, from 1.8) |
| PRH-LNX-005 | high | A protection of Linux was switched off (experimental, from 1.8) |
| PRH-LNX-006 | high | Logs or the command history of Linux were removed (experimental, from 1.8) |
| PRH-LNX-007 | medium | A Linux program was made to run as its owner (experimental, from 1.8) |
| PRH-LNX-008 | medium | A Linux account was made an administrator (experimental, from 1.8) |
| PRH-LNX-009 | high | The file with the passwords of Linux was read or copied (experimental, from 1.8) |
| PRH-LNX-010 | medium | A new key to sign in with was added on Linux (experimental, from 1.11) |
| PRH-LNX-011 | medium | A new account that can sign in was made on Linux (experimental, from 1.11) |
| PRH-MAC-001 | high | The Mac's own malware scanner found something (experimental, from 1.11) |
| PRH-AWS-001 | high | 5+ failed AWS console sign-ins from one address in 10 minutes (experimental, from 1.2) |
| PRH-AWS-002 | critical | 3+ failed AWS console sign-ins, then a successful one from the same address, within 30 minutes (experimental, from 1.2) |
| PRH-AWS-003 | high | The AWS root user signed in or used an access key (experimental, from 1.2) |
| PRH-AWS-004 | high | MFA removed from an AWS IAM user (experimental, from 1.2) |
| PRH-AWS-005 | high | An AWS access key created for another user (experimental, from 1.2) |
| PRH-AWS-006 | high | CloudTrail logging stopped or a trail deleted (experimental, from 1.2) |
| PRH-AWS-007 | medium | 8+ different AWS calls denied for one identity in 10 minutes (experimental, from 1.2) |
| PRH-AWS-008 | high | An AWS security group opened to the whole internet on ports other than 80 and 443, also by changing a rule (experimental, from 1.2) |
| PRH-AWS-009 | medium | CloudTrail event selectors changed (experimental, from 1.3) |
| PRH-AWS-010 | medium | An S3 bucket deleted (experimental, from 1.3) |
| PRH-AWS-011 | medium | 100+ different S3 objects read by one identity in 10 minutes (experimental, from 1.3) |
| PRH-AWS-012 | low | A Lambda function created or its code or configuration changed, except by a CI/CD pipeline's OpenID Connect session or CloudFormation (experimental, from 1.3) |
| PRH-AZ-001 | medium | An Azure role assigned (experimental, from 1.3) |
| PRH-AZ-002 | high | An Azure diagnostic setting or activity log alert deleted (experimental, from 1.3) |
| PRH-GCP-001 | medium | A Google Cloud IAM policy changed (experimental, from 1.3) |
| PRH-GCP-002 | medium | A Google Cloud service account key created (experimental, from 1.3) |
| PRH-GCP-003 | high | A Google Cloud log sink deleted or changed (experimental, from 1.3) |
| PRH-AUTH-011 | medium | Failed sign-ins for 38+ accounts across the whole site in an hour (experimental, from 1.3) |
| PRH-AUTH-012 | medium | Failed sign-ins for 12+ accounts in an hour that no success from the same address follows within 30 minutes (experimental, from 1.3) |

Every built-in rule has test cases (including real log lines), a runbook with recommended actions,
and ATT&CK tags verified against ATT&CK Enterprise v20.0 (the Suricata passthrough rules have
none: the technique depends on the signature, whose own MITRE metadata stays in the event). Their measured precision and recall on
simulated attacks are on the [[Simulator]] page. Known limits of each rule are listed in
[`docs/RULES.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/RULES.md#built-in-rules).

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
| Modifiers | `contains`, `startswith`, `endswith`, `re`, `cidr`, `gt`/`gte`/`lt`/`lte`, `exists`, plus `all`, `cased` and `urldecode` |
| Condition | Combines selections with `and`, `or`, `not`, parentheses and `1 of probe_*` |
| `aggregate` | Thresholds per group and time window: a count, distinct values, or a ratio. A group can name alternatives, such as `[[source.ip, source.host]]`: the address, or the host name when sshd logged one instead (from 1.1) |
| `sequence` | Ordered steps for the same entity, such as many failures followed by a success |

Strings match case-insensitively, `*` and `?` are wildcards, and `null` means the field is
missing. Regular expressions run on RE2, so matching time is linear and no pattern can hang a run.

## Commands

```bash
prohori rules validate path/to/rules/   # every problem with file and line
prohori rules list path/to/rules/       # valid rules with severity and ATT&CK tags
prohori rules test path/to/rules/       # run each rule against its test cases
prohori detect app.log --rules path/to/rules/   # run built-in and your rules over a log
```

## Importing Sigma rules (from 1.2)

```bash
prohori rules import-sigma ~/sigma/rules --out my-sigma-rules   # your own copy of Sigma rules
prohori detect Security.evtx --rules my-sigma-rules
```

The importer converts the subset Prohori's engine can express: field names and logsources from
a mapping table (Linux auth logs, web servers, Windows Security, Sysmon, CloudTrail, Zeek,
Suricata; from 1.3 also PowerShell, the Windows System log, Linux process creation,
Azure Activity and Google Cloud audit logs), the usual modifiers (from 1.3 also
base64, base64offset and `fieldref`), `1 of` / `all of`, keyword searches, `count() by` and,
from 1.3, correlation rules kept in the same file. Every rule it cannot convert
faithfully is listed with the reason; nothing is translated loosely. Of SigmaHQ's 3,164 rules
in November 2026, 1,815 convert in 1.2 and 2,344 from 1.3 (with auditd, Entra ID and correlation rules across files). Prohori ships no Sigma rules: they are
under the Detection Rule License 1.1, and a converted rule keeps the author (also in its title),
the Sigma id, references and the licence link. Details in
[`docs/RULES.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/RULES.md#importing-sigma-rules).

## How rules are evaluated

- Events are processed in one pass, in timestamp order. A configurable lateness lets slightly
  out-of-order events still count; events that arrive too late are dropped and counted.
- Sliding windows cover the last N minutes; tumbling windows cover fixed blocks such as each clock
  minute.
- When a threshold or sequence fires, that group starts again from zero, so one burst gives one
  alert.
- A sequence waiting for its next step follows the latest first step (from 1.3): a
  second sign-in restarts the 30-minute window of PRH-ACCT-001, so an attacker who signs in while
  the owner's window is still open is matched too.
- State is bounded: limits on buffered events and tracked groups, with counters when anything is
  evicted.
- Output is bounded too (from 1.1): `prohori detect` shows the first 100 alerts in its table
  (`--limit`) and counts the rest by severity, and `-f json` writes every alert as it is raised.

## Suppressions and allow-lists (1.1)

Exceptions for one site, such as a planned admin change or your own scanner, go in a
**suppressions file**, not in the rules. Every entry says which rule it silences (or `*`), what
it matches (the same field syntax as rules), why, who owns it and when it expires:

```yaml
suppressions:
  - id: planned-admin-onboarding
    rule: PRH-ADMIN-001
    match: {user.id: u-0001, time.hour|gte: 10, time.hour|lt: 18}
    timezone: Asia/Dhaka
    reason: Planned onboarding during office hours (change tickets)
    owner: security-team
    expires: 2027-06-30
allow_ips:
  - {id: vuln-scanner, addresses: [192.0.2.50], reason: Weekly scan, owner: it-ops, expires: 2026-12-31}
allow_asns:   # from 1.3: networks left out of travel and new-country checks
  - {id: company-vpn, asns: [64510], reason: VPN exits abroad, owner: it-ops, expires: 2027-06-30}
```

```bash
prohori rules validate --suppressions suppressions.yml
prohori incidents app.jsonl --suppressions suppressions.yml
```

- An alert is suppressed only when **every** event it lists matches an entry in force on the
  alert's day, so a suppression never hides another alert of the same incident.
- Suppressed alerts are never dropped: they are marked, counted per entry in every output, kept
  out of incidents and stored by the pipeline (the warehouse counts them apart).
- Allow-listed addresses also get no reputation points; the score breakdown says so.
- Expired entries warn on every run; an invalid file stops the command (exit 2).

On the simulator, the example file lifts PRH-ADMIN-001's precision from 0.5 to 1.0 without
losing a true positive. See
[Suppressions in `docs/RULES.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/RULES.md#suppressions-and-allow-lists).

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
4. Exclude activity that is benign everywhere with a `filter` selection and `and not filter`;
   put exceptions for one site in a suppressions file.
5. List false positives and link a response runbook.
6. Run `prohori rules validate` until it is clean.
7. Write `<name>.tests.yml` with cases that should and should not alert, and run
   `prohori rules test`.
