# Linux and macOS

> Since v1.8.0. New, and tried on GitHub's machines only. All rules for Linux are experimental.

| What | On Linux | On macOS |
| ---- | -------- | -------- |
| Watch live events | program starts, sign-ins, `sudo` | no: needs an entitlement from Apple |
| Rules of its own | 9 (PRH-LNX-001 to PRH-LNX-009, [[Detection Rules]]) | none |
| Act, with an undo | freeze a program, block an address, put a file aside | no |
| `prohori checkup` | 18 checks, read-only, every day by the service | 9 checks, read-only |
| Try it | `prohori drill pc` | no |

## Watching a Linux PC

It needs systemd and, to block addresses, nftables. The service runs as root, so its code has to belong to root:

```bash
sudo python3 -m venv /opt/prohori
sudo /opt/prohori/bin/pip install "prohori[endpoint]"
sudo /opt/prohori/bin/prohori service install
/opt/prohori/bin/prohori service status
```

- **It only reports** until you write a policy in `/var/lib/prohori/policy.yml`. The words are the same as on Windows ([[Endpoint Defense]]).
- **Who may ask it:** you, for the status; root, for everything; nobody else.
- **Remove it:** `sudo /opt/prohori/bin/prohori service uninstall`. It first lets go of what it holds.
- **Take everything back without Prohori,** as root: `nft delete table inet prohori` removes all blocks, `kill -CONT <pid>` lets a frozen program go on.

## Coming in v1.11.0: most of what Windows has

On Linux the service will also see:

- **What starts by itself:** units and timers, cron, start-up files, preloaded libraries; and new keys and accounts to sign in with. `prohori startup list --new --odd` shows it, `startup disable` switches one line
  or unit off, `startup restore` puts it back. What came with a package is left out.
- **Who changes documents** (Linux 5.17 or later): `prohori decoys place` works, and a program that makes documents unreadable is told with its name.
- **Who connects to whom:** sweeps, regular visits, floods, addresses on the blocklists, and shells or unknown programs that wait for calls. Not in WSL or containers, where programs are numbered differently.
- **One program cut off the network,** also when it is started again, with the same undo as everything else.
- **`prohori check-pc` and `prohori help-me`,** in English and Bangla, with steps that fit a Linux PC.

On a Mac (macOS 13 or later) a small service will watch program starts, sign-ins over SSH, `sudo`, what Apple's own scanner finds, and what starts by itself. You have to allow it yourself under System Settings >
Privacy & Security > Full Disk Access; without that it lists the programs every second. It can freeze a program and put a file aside, and nothing else yet. The guide with every step comes with the release in
docs/ENDPOINT.md.

**After the update on Linux,** install the service again, so that it gets everything: `sudo /opt/prohori/bin/prohori service uninstall`, then `sudo /opt/prohori/bin/prohori service install`. The data stay.

## What it cannot do today (v1.8.0 to v1.10.0)

- Network connections, DNS lookups and file changes are not read on Linux yet, so the rules about them stay silent.
- A single program cannot be cut off the network. It can be frozen.
- A command that is over within a moment has done its work before it can be frozen.
- A Mac gets the checkup only.

More: [docs/ENDPOINT.md](https://github.com/UtshaBasak/Prohori/blob/v1.8.0/docs/ENDPOINT.md#linux).
