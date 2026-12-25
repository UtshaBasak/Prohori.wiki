# Simulator

`prohori simulate` writes realistic attacks as log files, so you can try Prohori without real
logs and see how well its rules work.

**Nothing is attacked and nothing is sent anywhere.** The simulator only writes files, every IP
address comes from the ranges reserved for documentation, and every account is made up.

```bash
uv run prohori simulate --list                                  # scenarios and parameters
uv run prohori simulate account-takeover --seed 1 --out out/    # write one
uv run prohori triage out/account-takeover.jsonl -o triage/     # and investigate it
uv run prohori simulate ssh-bruteforce --out out/ --variant heldout
uv run prohori simulate web-scanning --out out/ --set rate=10 --set attempts=300
```

The same seed always gives exactly the same files.

## Scenarios

| Scenario | Log | What happens |
|----------|-----|--------------|
| `ssh-bruteforce` | `auth.log` | Password guessing against root and common user names |
| `password-spraying` | app JSON | One password tried against many accounts |
| `credential-stuffing` | app JSON | Stolen logins replayed; a few still work |
| `token-reuse` | app JSON | Stolen session tokens replayed |
| `account-takeover` | app JSON | One account's password guessed, then 2FA disabled and the payout number changed |
| `impossible-travel` | app JSON | A phished password used from another continent half an hour after the owner signed in at home, then the payout number changed (from 1.3; measures the account-history checks) |
| `web-scanning` | access log | A scan for admin tools, backups and leaked files |
| `injection` | access log | SQL injection, cross-site scripting and path traversal attempts |
| `admin-misuse` | app JSON | A hijacked admin session at night grants admin rights to another account |
| `windows-intrusion` | Sysmon and Windows Security (Winlogbeat JSON) | A macro document runs encoded PowerShell, installs a service, reads lsass and signs in to a server; defanged (from 1.2) |
| `windows-signin` | Windows Security (Winlogbeat JSON) | Remote-desktop password spraying and guessing on a server, a sign-in, then a new account added to Administrators (from 1.2) |
| `bot-abuse` | app JSON | A scraper that runs into the rate limit and the bot check (since 1.12) |
| `lockout-campaign` | app JSON | Somebody who locks many accounts (since 1.12) |
| `id-probing` | app JSON | Somebody who counts through other people's orders (since 1.12) |
| `aws-intrusion` | AWS CloudTrail (JSON Lines) | Console password guessing and a sign-in without MFA, then a key for another user, enumeration with it, MFA removed, SSH opened to everyone and logging stopped (from 1.2) |

Each attack is hidden in normal activity: staff and customers signing in, mistyped passwords,
a few customers behind one shared office or carrier address, a search-engine crawler, owners
changing their own settings, and planned admin work. These are the cases that cause false
alarms.

## Where the addresses come from

Since step 28c the simulator spreads its customers over many networks, as on a real site
(address model 2): each has one home address, 18 % on IPv6 in a network of their own (the share
APNIC measured for Bangladesh, where the simulated shop is) and the rest on IPv4. Attackers use
a network of their own. Some careful attackers stay inside one provider's network; others spread
over many. Every output records the model it was made with. Before, every customer shared one
network, which made the per-network rule look worse than it is.

## Three versions of each attack

- **default:** the attack as the rules were designed to catch it.
- **heldout:** the same attack done the way a careful attacker would: slower, from more
  addresses, with a normal browser's name, disguised, or at a different hour.
- **heldout2** (from 1.1): slower still, from twice the addresses spread over several networks.
  It was added after the 1.1 sign-in rules were written, to check they were not tuned to
  `heldout`.

## What you get

`--out DIR` receives the log, a labels file saying for every line whether it is part of the
attack, and `manifest.json` with the settings, the parser to use (and the year for `auth.log`),
file fingerprints and the rules expected to catch each attack.

## How well the rules work

`scripts/evaluate_rules.py` runs every scenario five times in each version and scores the
alerts against the labels. On the eight scenarios the sign-in, web and admin rules were made for, all 40 default attacks are caught. With the 1.1 rules, 40 of 40
`heldout` attacks (35 with the 1.0 rules) and 35 of 40 `heldout2` attacks (30 before) are caught
by at least one expected rule, with no new false positive; credential stuffing went from never
caught to always caught. On the step-28c simulator the per-network rule also catches spraying
from one provider network in every run. Password spraying spread over many networks was
missed until PRH-AUTH-012 (1.3), which counts failures no success follows; scored once
on fresh held-out runs after its threshold was committed, it caught 5 of 5 with no false alert
(ADR-0055). The
before-and-after table is in
[docs/RULES.md](https://github.com/UtshaBasak/Prohori/blob/main/docs/RULES.md#evasion-resistant-rules-before-and-after),
the per-rule numbers in
[docs/SIMULATOR.md](https://github.com/UtshaBasak/Prohori/blob/main/docs/SIMULATOR.md#results)
and the method in the
[case study](https://github.com/UtshaBasak/Prohori/blob/main/docs/case-studies/evasion-resistant-rules.md).

These are synthetic results, and the same person wrote the rules and the attacks; test the rules
on your own logs before relying on them.
