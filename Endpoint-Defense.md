# Endpoint Defense

Prohori is a real-time defender for your own Windows PC, and for a Linux PC: it watches processes,
files and the network (on Windows also devices) and can contain a threat early enough to keep its
blast radius small. On a Mac it watches and tells. It adds to Windows Security; Microsoft Defender stays on.

> **Status:** v1.11.0 released. The background service (since v1.3.0) watches live
> Windows events in observe mode, keeps a tamper-evident audit log and runs the security checkup
> daily; it acts only when your policy says so, and every action has an undo. The guard for AI
> coding agents and MCP tools came with v1.4.0 (below). Linux came with v1.8.0 and Macs with v1.11.0
> ([[Linux and macOS]]).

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
  - id: ransomware
    when: {rule: 'PRH-RANSOM-*', severity: '>=high'}
    do: [suspend_process, block_process_network]
    mode: ask
    ttl: 30m
```

```bash
uv run prohori policy validate samples/policy.yml
uv run prohori policy explain samples/alerts/endpoint-alerts.jsonl --policy samples/policy.yml
```

With `mode: ask` Prohori asks before it acts. The program runs on meanwhile, and a question nobody answers is closed after 12 hours:

```bash
prohori respond waiting          # what it wants to do, and why
prohori respond approve prop-57  # do it (administrator rights needed)
prohori respond decline prop-57  # leave it; a downloaded program may then run without a question
```

**Since v1.9.0:** Prohori tells you by itself. A window on your screen (on Linux a desktop notification) says what it froze or blocked, what it asks,
and critical alerts: one window at a time, at most six an hour, and none that asks for anything or answers a question. `prohori summary` shows the last
days in five lines, and once a week you get them as a message.

After a change to the installed policy, `prohori policy reload` puts it into force.

`explain` shows, for each alert, which playbook would fire, at which mode, which actions, and
why. It never acts.

## Built so far

- **Endpoint event fields:** `file.entropy`, `device.*` and `power.state` ([[Event Schema]]).
- **A fake PC for tests (`FakeOS`):** every endpoint feature is tested on an in-memory Windows
  machine, never on a real one.
- **A low-latency path:** endpoint events are checked by the rules the moment they arrive, and
  each alert gets its policy decision at once. Prohori's own share of the time from event to
  decision is under 2 milliseconds at the 95th percentile, measured with every
  built-in rule loaded. The target is 50 ms.
- **Scenarios:** scripted attacks replayed on the fake PC, with the alerts and decisions they
  should lead to.
- **A tamper-evident audit log:** every alert and decision can be recorded so that any
  changed, removed, reordered or cut-off record is caught (`prohori audit verify`, which names
  the first broken record). It survives crashes and can keep a copy of its checkpoints on a
  second drive. Its signing key is kept in Windows Credential Manager; the installed service keeps
  its own in a file that only SYSTEM and administrators can read.
- **A response engine, with a Windows backend tested on GitHub's Windows machines:** every policy action can be
  carried out and undone. Each action is checked again on the live machine, written to the
  audit log before it runs, and undone at the next start if Prohori stopped part-way. Network
  blocks and isolation end by themselves; more than 10 automatic actions a minute make Prohori
  ask first. `prohori respond list` shows what is in effect; `prohori respond undo` and
  `release --all` undo actions, and `prohori-recover.ps1` (plain PowerShell, no Python) undoes
  them without Prohori.
- **The core of the background service** (`prohori service status`): it runs the response
  engine and the audit log, writes a heartbeat every minute, and reports when Prohori was
  stopped without notice (a shutdown, restart or sleep records itself first, so it never raises
  a false alarm). Programs talk to it over a protected named pipe: only SYSTEM, administrators
  and you may connect, other computers never; undoing actions, resetting the self-limit,
  reloading the policy or stopping it needs an administrator prompt. Before sending anything,
  the command line checks that the program answering is the real installed Prohori, so a fake
  one cannot show a false "protected".
- **The service, built as a real Windows service with its own Python:** a GitHub test machine
  installs it, queries it, stops it and removes it on every change. It ignores Python settings
  and files in folders you can write to, takes over its folders in `C:\ProgramData\Prohori` at
  every start (anything a normal user planted there is deleted, never used), and signs its audit
  log with a key only SYSTEM and administrators can read. A shutdown, restart or sleep is
  recorded, so only a kill or a power cut shows as "stopped without notice".
- **Commands to install, start, stop and remove it** (`prohori service install --from FOLDER`,
  `start`, `stop`, `uninstall`): each shows the Windows administrator prompt, and only Prohori's
  own installed program runs behind it, never your Python, which any program running as you
  could change. Uninstall first undoes temporary measures (frozen processes, network blocks,
  isolation) and removes nothing if that fails; quarantined files and disabled startup entries
  stay as they are, and your data folder is kept unless you ask. Each install has its own
  folder, so a reinstall is never touched by what an earlier uninstall left behind.
- **Live Windows events:** the service reads Windows' own logs as they are written (Security,
  PowerShell, Task Scheduler, Microsoft Defender, System, and Sysmon when it is installed) and
  checks every event at once. On a GitHub test machine an alert follows the event in under a
  second (0.67 s at the 95th percentile in one measured run). It ignores what Prohori itself does, keeps its place in
  each log across restarts, and `prohori service status` lists what it cannot see: no Sysmon,
  or a Windows logging setting that is off.
- **Sysmon set-up:** `prohori service sysmon` says whether this PC has Sysmon (installed, or
  built into Windows 11 24H2/25H2 from the March 2026 update and Windows Server 2025) and
  whether Prohori reads it. `--install` sets it up behind the administrator prompt with
  Prohori's configuration: it turns the built-in feature on, or saves the configuration of a
  Sysmon you installed before replacing it. Prohori never downloads Sysmon itself. While Sysmon
  is read, Windows' own process-start events are skipped so nothing is counted twice. On a
  GitHub test machine an alert on a Sysmon event follows it in about a second (1.04 s at the
  95th percentile), almost all of it Sysmon's own delay; Prohori adds about 6 ms.
- **Without Sysmon or process logging,** Prohori lists running processes once a second, and the
  status warns that programs running for less than a second are missed.
- **Security checkup:** `prohori checkup` shows which of 34 Windows protections are on
  (antivirus, SmartScreen and Smart App Control, firewall, memory integrity, Secure Boot, drive
  encryption, updates, UAC, SMBv1, Remote Desktop, logging and more), what each one is for, and
  what to do about those that are not, most important first. It only reads; anything it cannot
  read says so instead of guessing.
- **Fixes:** for 22 of the findings, `prohori checkup fix ID` asks the service to change the
  setting, and `prohori checkup fix --undo ID` puts it back. Each fix writes the old values to
  the audit log before it changes anything, reads the setting back, runs the check again, and
  puts everything back if the check still fails. A setting held by a group policy, or one the
  Windows edition lacks, is refused. Fixes are not containment: releasing or recovering leaves
  them alone, and removing Prohori's data is refused while one is in effect.
- **Daily checkup in the service:** a few minutes after each start and once a day, the service
  runs the checkup as SYSTEM and alerts when a protection got weaker since the run before
  (PRH-WIN-008 for high-risk protections, PRH-WIN-009 for the rest). Defender switching off
  real-time protection is alerted at once (PRH-WIN-007), and the service checks its own audit
  log every day (PRH-WIN-010). Checks that only go out of date and changes made with
  `prohori checkup fix` do not alert. While the service runs, `prohori checkup` shows its
  answer, read as SYSTEM, so every check has one even from an ordinary prompt (`--local` reads
  from your prompt instead).
- **Installing it:** the service build, `prohori-service-windows-x64.zip`, is attached to the
  [v1.11.0 release](https://github.com/UtshaBasak/Prohori/releases/tag/v1.11.0); the steps (a
  restore point first) are in
  [docs/ENDPOINT.md](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#installing-it-on-your-pc).

## Protection you do not have to write (since v1.9.0)

- **[Ready-made policies](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#ready-made-policies):** `prohori policy init --level watch`, `ask` or `protect` puts one into force without a line of YAML, and
  `prohori policy show` tells in plain words what is in force. Begin with `watch`; `protect` can also stop an honest program, until you let it go.
- **[Switching off what starts by itself](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#what-starts-by-itself):** `prohori startup disable ID` for sign-in entries, scheduled tasks, services and more, and
  `prohori startup restore ID` puts it back exactly. What belongs to Windows is refused.
- **[Ransomware shield, second part](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#ransomware):** changes in place, unreadable files in the place of documents and vanished shadow copies are noticed, false
  passwords lie as bait, and a program is frozen with everything that belongs to it.
- **More closed folders:** `prohori checkup protect FOLDER` has Windows itself let only known programs write there. The checkup says whether there is a backup.
- **Limits for an AI agent:** so many changes or tokens in one session, then it is paused.

## Seeing more (since v1.10.0)

**Before you open or install something**

| Question | Command |
|----------|---------|
| [May I open this file?](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#may-i-open-this-file) Archives, disk images, Office files, PDF, pages, shortcuts | `prohori file check FILE` |
| [Is this mail what it seems?](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#is-this-mail-what-it-seems) Its origin, its links and what is in its attachments | `prohori mail check MAIL.eml` |
| [Which of my programs has a hole that attackers use now?](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#programs-with-holes-attackers-use) | `prohori outdated` |
| [Is this password known from a leak?](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#known-passwords) The password never leaves the PC | `prohori password check --online` |
| [Which files hold keys or passwords in the open?](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#keys-and-passwords-lying-in-files) It never shows the value | `prohori secrets scan FOLDER` |
| [Who talks to whom?](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#the-network-around-you) By program, with signature and blocklists | `prohori connections` |
| [Which doors does my router hold open?](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#the-network-around-you) | `prohori router` |

**Watched by the service**

- **[Five more alerts](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#live-windows-events) from Windows' own logs:** Microsoft Defender found malware, Remote Desktop was switched on, a new account was made, a program for remote
  access starts for the first time, and a command that a false "I am not a robot" page had you put into the Run window. PowerShell 7 is watched like Windows PowerShell.
- **Who follows the keyboard:** Windows itself reports it. Prohori sees which program, never what is typed.
- **Where programs go:** live connections and names are compared with the blocklists you downloaded (`prohori intel update`), and a program that begins to wait for calls is told.
- **[Sticks and disk images](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#programs-on-sticks-and-disk-images),** libraries put under honest programs, programs that may read your browser's memory, and documents that get
  strange endings by the dozen.
- **[Files you watch](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#files-you-watch):** name them in the policy, and a change is told.
- **[Has my PC been hacked?](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md#has-my-pc-been-hacked)** also looks through the logs of PowerShell, the Task Scheduler, WMI and Remote Desktop.

**A new fix:** `prohori checkup fix encrypted-dns` has Windows 11 ask Quad9 for names, encrypted. Names of known malware and false sites get no answer. The undo is exact.

Some of these need Sysmon; whoever has it runs `prohori service sysmon --install` once more for the new settings. All new rules are experimental: how often they speak falsely in daily use is not
known yet.

## AI agents, Linux and Macs (since v1.11.0)

- **Hidden orders** in texts your agent reads are recognised by what they do (setting your rules aside, keeping you in the dark, wanting keys moved), not by a list of sentences. On a set of attacks written without
  sight of the guard it stops 31 of 60, before it was 20. Half still pass: keep reading what your agent wants to do.
- **MCP servers held closer:** the service keeps a fingerprint of what you approved, and a server ends with its proxy.
- **`prohori agents fix`** can have an agent ask again, narrow an allow-list, keep other users from its files and pin a server to a commit; each fix can be undone.
- **`prohori drill agents`** tries every way in, without harming anything.
- **Linux and Macs:** see [[Linux and macOS]].

## Suspicious programs and scripts (since v1.6.0)

Eleven rules (PRH-EXEC-001 to PRH-EXEC-011, [[Detection Rules]]) look at how programs are started and at what PowerShell
scripts do: scripts opened from a document or chat, Windows tools that run code from the internet, hidden or disguised
PowerShell, tampering with Defender. By default Prohori only alerts. With this playbook it freezes the program until you
decide:

```yaml
mode: enforce
playbooks:
  - id: suspend-and-ask
    when: {rule: 'PRH-EXEC-*', severity: '>=high'}
    do: [suspend_process]
    mode: enforce
```

`prohori respond list` shows what is frozen, `prohori respond undo ID` lets it run on. Watch the alerts for some days first:
developer tools can raise them, and an `allow` entry can name the program that starts them. A program that needs less than
about a second is over before the hold.

## Malware and ransomware (since v1.6.0)

The service recognises more of what malicious programs do. It alerts; it freezes or blocks only when your policy says so. All of it is
new and marked experimental. Most needs Sysmon: run `prohori service sysmon --install` again after updating.

- **[Programs nobody vouches for](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#programs-nobody-vouches-for):** the first start of a program without a trusted signature, and programs
  that pretend to be a part of Windows.
- **[Ransomware](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#ransomware):** `prohori decoys place` puts small hidden files among yours; a program that changes one gives itself
  away. An alert also comes when Windows' own backups are destroyed.
- **[The vault](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#the-vault):** older versions of the folders your policy names, where your programs cannot change them.
  `prohori vault list` and `prohori vault restore` bring them back.
- **[What starts by itself](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#what-starts-by-itself):** `prohori startup list`, with alerts for odd new entries and for a changed proxy, DNS
  server or browser policy.
- **[Spreading to other computers](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#spreading-to-other-computers)** and other computers that probe this one.
- **[Programs that take orders](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#programs-that-take-orders):** reports at regular times, miners, floods of connections.
- **[Limits for programs](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#limits-for-programs):** slow down or freeze what uses too much of the PC.

**Update from 1.3.0 to 1.5.0:** these versions could overlook a program for ten minutes when Windows gave it the process number of an
ended helper of Prohori. Since 1.6.0 this is closed. Run `prohori service uninstall` (your policy and audit log are kept), then install the new
build.

## Spyware, network, start of the PC and devices (since v1.7.0)

New and marked experimental. None of it needs Sysmon. What is on the PC when the service looks for the first time counts as known.

- **[Saved passwords and keys](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#saved-passwords-and-keys):** `prohori credentials watch` has Windows record who reads your browsers'
  passwords and your key files; the service alerts when a strange program does. The first read is seen, not prevented.
  `prohori credentials find DIR` shows which files hold a key in plain text, never the key itself.
- **[Camera and microphone](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#camera-and-microphone):** `prohori senses` shows who used them. Prohori itself records nothing.
- **[The network around you](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#the-network-around-you):** alerts for a router that suddenly answers from other hardware, a false Wi-Fi
  and a new certificate authority. `prohori neighbours refuse` closes this PC to other devices of the network, `allow` takes it back.
- **[What the PC starts from](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#what-the-pc-starts-from)** and **[new drivers](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#new-drivers):** changes of the firmware, the boot programs
  and the drivers. They are told, never removed.
- **[What is plugged in](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#what-is-plugged-in):** new keyboards, disks and cards. Your policy can lock the screen for a new keyboard.

A new keyboard or card, a false Wi-Fi and a firmware update were tested with made-up data only, not yet with real devices.

## One story instead of many alerts (since v1.8.0)

An attack raises several alerts. The service joins those that belong together, by the programs that started each other and the files they wrote.

```powershell
prohori story list                              # the stories so far
prohori story show story-1                      # what started it, the alerts, what was touched, what Prohori did
prohori story show story-1 -f html -o story.html
```

- **[Several signs together](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#one-story):** when alerts of three different kinds belong to one story, PRH-STORY-001 says so once. A policy can
  answer that alone, so you are asked only when it is serious.
- A story is kept on this PC. As a page or PDF, account names and known keys are replaced; read it before you share it.

## Try it yourself (since v1.8.0)

`prohori drill pc` does three harmless things that look like steps of an attack, and shows how soon the service alerts. It needs no administrator and
no network, touches none of your files and takes everything away again. `prohori drill agents` does the same for the guard of your AI agents.
[How soon Prohori answers](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#try-it-yourself) to 14 kinds of attack was measured on GitHub's machines.

## Attacks on Prohori itself (since v1.8.0)

The service [alerts](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#attacks-on-prohori-itself) when it was ended while the PC ran on, when a flood made it miss events, when a log it reads fell
silent, and when its policy lets more through than before. Somebody with administrator rights can still switch it off; you will know.

**Update from 1.3.0 to 1.7.0:** taking back a quarantine followed links, so that a program could have a file put into a system folder. 1.8.0 closes this.
Update before you take back a quarantined file.

## Has my PC been hacked? (since v1.5.0)

`prohori check-pc` looks back over what Windows itself recorded in the last 30 days, without anything installed
beforehand: sign-ins, new services, emptied logs and what Microsoft Defender found. It answers in plain words (signs of
an attack, worth a look, or nothing suspicious), says what to do, and says how far back it could see. It only reads.
It also looks at the places where attackers hide: programs that start by themselves, Remote Desktop, the hosts file and
what Microsoft Defender was told to ignore.
It answers in English or Bangla (`-l bn`), and `--bundle` saves a file for somebody who helps you.
"Nothing suspicious" does not prove that a PC is clean.

## I think I've been hacked (since v1.5.0)

`prohori help-me` asks what happened, then says what to do, in order and in plain words, and whom to call.

```powershell
prohori help-me                            # asks what happened
prohori help-me scam -l bn                 # a scam call, in Bangla
prohori help-me ransomware -o plan.html    # also as a page to print
```

- Situations: `scam`, `ransomware`, `account`, `program`, `lost` and `unsure`.
- The plan needs no internet. Every step names the public guidance it comes from (CISA, NCSC, No More Ransom, Microsoft and
  others), with telephone numbers for Bangladesh. Since v1.9.0: a place to report to in seven more countries.
- After your yes it also looks at the PC, and `--bundle` saves a file for your bank or the police.
- With the Prohori service running it offers to cut the PC off the network for one hour, to freeze a remote-access program, or
  to quarantine a program you do not know. Each needs your yes and Windows' administrator prompt, and can be taken back
  with `prohori respond undo ID`.
- This is general advice. If you are in doubt, ask a professional or somebody you trust.

## The AI-agent guard (since v1.4.0)

An AI coding agent such as Claude Code runs commands and edits files for you. The guard is a
Claude Code hook that looks at each tool call before it runs. It never answers "allow" on its
own: it lets Claude Code ask you as usual, asks you itself, or refuses. If the check fails, it
asks instead of letting the call through.

- **Commands and file changes are read before they run,** in bash, PowerShell or cmd, through
  quoting, substitutions, nested shells and encoded commands. Refused: deletes in system, key,
  `.git` and personal folders, force pushes, turning Defender, the firewall, Prohori or logging
  off, elevation and clearing logs. Asked first: pushes, pull requests, uploads, email and other
  outbound actions, wide deletes, and commands it cannot see into. `prohori guard check COMMAND`
  shows what it would do and why.
- **Deletes you can take back:** a large or wide delete you allow is moved into a staging folder
  (`prohori guard staged`, `restore ID`, `purge`).
- **A brake on runaway agents:** more than 40 changing calls a minute pauses the session until
  `prohori guard resume`.
- **Snapshots and rollback:** before a change, the files, folders, registry keys, environment
  variables and git state it touches are copied. `prohori guard rollback ID` puts them back
  without overwriting later edits, and the service's audit log records each change with its
  hashes.
- **What did my agent do?** `prohori agents sessions` lists the sessions the guard saw, and
  `prohori agents session ID` tells one as a story: files changed, commands run, what was refused,
  asked about or staged, hosts named, and the command that puts each change back. The guard's hook
  keeps this log on your PC with secrets blanked out; no service is needed. In Claude Code a hook
  after each call notes whether it ran, so a change you declined is not counted (print
  `prohori guard hook-config` again to get it).
- **Keep or show a session:** `prohori agents session ID -f html -o session.html` (or `-f pdf`)
  writes the whole story to one file. Recognised passwords and keys are replaced; file names,
  commands and host names are not, so read it before you share it. `--summary` adds a paragraph by
  a language model on your own PC (Ollama); a session is never sent to another machine.
- **Undo a whole session:** `prohori agents rollback ID` puts back the files, registry keys,
  environment variables, git state and staged deletes one session changed. It shows everything
  first and asks at your terminal. Anything you or another program changed in between or since is
  left alone and listed, and so is what cannot be undone, such as a push. The rollback itself can
  be undone, and agents may not run it. It works best with Claude Code; for other agents, files
  changed by shell commands are left as they are.
- **Measured, misses included:** a benchmark of synthetic attacks and ordinary work shows how much the
  guard stops, what it misses and why, and how often it asks for nothing
  ([results](https://github.com/UtshaBasak/Prohori/blob/main/docs/AGENT_BENCHMARK.md)).
- **Try your own set-up:** `prohori drill agents` describes harmless versions of agent attacks to every
  hook that is set up, to the guarded shell and to the MCP proxy, and shows what they answer. Nothing described is carried out.
- **Packages an agent installs** are checked first: look-alike names are asked about, packages known to be
  malicious are refused ([[Supply Chain]]).
- **Passwords and keys stay in:** a command that would send one of 25 kinds of secret out is
  refused; reading secret files or writing keys into code is asked about. Audit records keep the
  command with every secret blanked out.
- **The agent's own files:** writes to its instruction files (`CLAUDE.md`, `AGENTS.md`, editor
  rules), its memory and its settings are checked for hidden instructions, and removing
  Prohori's hook from settings is refused. `prohori guard integrity` compares them with approved
  copies and can put one back.
- **The service checks those files too:** every half hour, read-only, it looks at the installing
  user's agent files from outside the agent's session, never following links or junctions, and
  alerts once (PRH-WIN-011) when the hook is removed from settings or hidden instructions
  appear. `prohori service status` shows the last look.
- **Other agents' hooks:** Cursor, Gemini CLI, Codex CLI and Cline get the same checks through
  their own pre-tool hooks; `prohori guard hook-config --agent cursor` (or `gemini`, `codex`,
  `cline`) prints the settings to add. Gemini CLI, and Cursor for shell commands, can ask you;
  where an agent cannot (Codex CLI, Cline, Cursor's file tools), what the guard would ask about
  is refused, with the reason. A hook that fails refuses the call. Those agents' hook files are
  protected like Claude Code's settings.
- **Agents without hooks:** `prohori guard exec -- COMMAND` runs a command under the same checks.
  The guarded shell `prohori-shell` stands in for the shell an agent or tool runs its commands
  with (set it as the agent's shell, or as `COMSPEC` on Windows and `SHELL` elsewhere): each
  `cmd /c`, `powershell -Command` or `bash -c` command is checked first and then runs in the
  real shell unchanged. Refused commands do not run (exit code 4); with no one at a terminal to
  answer, an ask is a refusal. `prohori guard shell` shows how to set it up.
- **Agents' process trees:** the service recognises Claude Code, Codex CLI, Gemini CLI, Cursor
  CLI, aider, opencode, Qwen Code and Amp when they start, and follows every program they start
  (and those programs' children), hook or no hook. When one agent's processes delete 100 files
  within a minute, PRH-WIN-013 is raised; a policy can freeze the agent's whole process tree in
  one undoable action and put the deleted files back from a copy of the agent's working folder,
  taken when the agent starts (only when the policy can restore, and only for folders up to
  5,000 files and 256 MB). Your own programs, and your terminal inside an editor, are not
  followed. A script an agent started that writes or deletes a file in a key folder (`.ssh`,
  `.aws`, ...) or a Startup folder raises PRH-WIN-014. Prohori's Sysmon configuration logs file
  deletes in your folders under `C:\Users` (not `AppData` or `node_modules`); run
  `prohori service sysmon --install` again to apply it. Tested live on a Windows machine: a fake
  agent's script deleting 300 files was frozen with its whole tree after 201, and all 201 came
  back.
- **Network destinations:** the guard reads which hosts a command connects to (`curl`, `wget`,
  `Invoke-WebRequest`, git remotes, `ssh`/`scp`, name lookups, package tools, interpreters), and
  where its traffic really goes (proxies, jump hosts, settings such as `HTTPS_PROXY`,
  `git config http.proxy`, `npm config set registry`). In the default `ask` mode it asks before
  a command reaches a host outside the agent's allow-list (model services, package registries
  and code hosts, plus hosts in the administrators' policy); `allowlist` refuses, `open` only
  records. A host it cannot read (`curl https://$HOST/`) counts as unknown. Every host is
  logged in the audit log; `prohori guard destinations` lists them per session. Writing a
  settings file that redirects traffic (`.npmrc`, `.curlrc`, `pip.ini`, `.gitconfig`,
  `~/.ssh/config`) is judged the same way, and Gemini CLI's and Cline's web fetches are checked
  like Claude Code's.
- **Firewall rules for agents:** in the `allowlist` mode, while an agent with its own program
  (`claude.exe`, `codex.exe`, ...) runs, the service adds outbound Windows Firewall block rules
  for that program over every address except the allow-list's and loopback. The service
  resolves the allowed names itself every 10 minutes; the rules go when the agent ends, when the
  service stops, on uninstall and on `prohori respond release --all`. Agents run by `node` or
  `python` get no rules, and programs the agent starts are not covered. Tested live: the rule
  was in place 7.7 s after the agent started and gone 4.2 s after it ended.
- **The project folder:** a write or delete outside the agent's project folder (the folder the
  agent names, or the one its session started in, widened to its git work tree) is asked
  about; temporary folders, package caches and the agents' own folders are fine. The policy's
  `guard.boundary` can turn it off, make it a refusal, or allow more folders. Agents without
  hooks are watched through their process trees: when an agent's processes reach a host off
  the allow-list (PRH-WIN-016) or delete files, or drop a program or script, outside the
  project (PRH-WIN-015), the service raises one alert per host or folder, and a policy can
  freeze the agent's tree. Tested live: both alerts came 6.5 s after a fake agent started.
- **Content from outside:** after a web fetch, a search, a shell command or an MCP tool, a
  second hook reads the result for hidden instructions aimed at the agent (hidden page text,
  instruction phrases, invisible characters, encoded text) and warns the agent and you; it never
  blocks. `prohori scan FILE...` checks saved pages and files the same way (exit code 3 when
  something is found). Measured on a labelled set of 48 files: 92 % precision, 96 % recall.
- **MCP servers behind a proxy:** `prohori mcp wrap FILE --write` runs each local MCP server
  through Prohori's proxy. Each tool's description is pinned by its hash the first time; if a
  server changes or adds a tool later, or its first descriptions carry hidden instructions, the
  server is suspended (its tools hidden, its calls refused) and PRH-WIN-012 is raised until you
  approve with `prohori mcp approve NAME` at your terminal. Optional allow-lists in the
  administrators' policy limit which folders and web hosts a tool may reach; calls whose
  arguments carry a password or key are refused; results with signs of hidden instructions get
  a warning first. `prohori mcp pins` lists the servers.

Wiring it into Claude Code: `prohori guard hook-config` prints the settings to add; it writes
nothing, or `prohori agents fix` adds them for you (below).

### The AI setup checkup

`prohori agents check` lists the AI agents and AI apps on the PC (Claude Code, Claude Desktop,
Cursor, Windsurf / Devin Desktop, VS Code with GitHub Copilot, Cline, Roo Code and Continue,
Codex CLI, Gemini CLI, Aider, Ollama, LM Studio), what each may do without asking, which MCP
servers they start, and what in that setup is risky: approval skipped, allow-lists that allow
any command, MCP servers run from an unpinned package or a web address, keys written in plain
text (never shown, only where and what kind), Claude Code, Cursor, Gemini CLI, Codex CLI or
Cline without Prohori's hook, MCP servers
outside the proxy, model servers open to the network, and agent files other users of the PC
may change. It only reads; a file it cannot read is listed as not checked.

`prohori agents fix ID` fixes one finding after showing the change and asking at your
terminal: it adds Prohori's hooks to Claude Code, runs a file's MCP servers behind the proxy,
pins an MCP package at an exact version, makes Ollama listen on this PC only, or moves an MCP
server's key out of the settings file into Windows Credential Manager. A moved key is replaced
by a reference that Prohori's MCP proxy reads when it starts the server, and it is never
written anywhere else. Each fix is recorded before it is made, and `prohori agents fix --undo
FIX` takes it back without overwriting anything you changed since. Of settings files, only
plain JSON ones are changed; the Ollama fix changes your user environment (`OLLAMA_HOST`).

Details: the threat coverage table, safety rules R1 to R12, speed targets, the full policy
format and recovery are in
[docs/ENDPOINT.md](https://github.com/UtshaBasak/Prohori/blob/main/docs/ENDPOINT.md).
