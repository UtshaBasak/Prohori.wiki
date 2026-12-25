# Linux and macOS

> Since v1.8.0, and much more since v1.11.0. Tried on GitHub's machines only. All rules of its own for Linux and Macs are experimental.

| What | On Linux | On macOS |
| ---- | -------- | -------- |
| Watch live events | program starts, sign-ins, `sudo`, connections, names, changed documents | program starts, sign-ins, `sudo`, finds of Apple's scanner |
| Rules of its own | 11 (PRH-LNX-001 to PRH-LNX-011, [[Detection Rules]]) | 1 (PRH-MAC-001) |
| What starts by itself | listed, compared, can be switched off | listed and compared |
| Act, with an undo | freeze a program, cut it off the network, block an address, put a file aside | freeze a program, put a file aside |
| `prohori checkup` | 18 checks, read-only, every day by the service | 9 checks, read-only, every day by the service |
| `prohori check-pc`, `help-me` | yes | `help-me` only |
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

## What it sees (since v1.11.0)

On Linux the service also sees:

- **What starts by itself:** units and timers, cron, start-up files, preloaded libraries; and new keys and accounts to sign in with. `prohori startup list --new --odd` shows it, `startup disable` switches one line
  or unit off, `startup restore` puts it back. What came with a package is left out.
- **Who changes documents** (Linux 5.17 or later): `prohori decoys place` works, and a program that makes documents unreadable is told with its name.
- **Who connects to whom:** sweeps, regular visits, floods, addresses on the blocklists, and shells or unknown programs that wait for calls. Not in WSL or containers, where programs are numbered differently.
- **One program cut off the network,** also when it is started again, with the same undo as everything else.
- **`prohori check-pc` and `prohori help-me`,** in English and Bangla, with steps that fit a Linux PC.

On a Mac (macOS 13 or later) a small service watches program starts, sign-ins over SSH, `sudo`, what Apple's own scanner finds, and what starts by itself. You have to allow it yourself under System Settings >
Privacy & Security > Full Disk Access; without that it lists the programs every second. It can freeze a program and put a file aside, and nothing else yet. Every step is in the
[guide](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#macos).

**After the update on Linux,** install the service again, so that it gets everything: `sudo /opt/prohori/bin/prohori service uninstall`, then `sudo /opt/prohori/bin/prohori service install`. The data stay.

## What it cannot do today

- **Linux:** connections by program are not seen in WSL or containers, and changed documents need Linux 5.17 or later.
- **Mac:** no blocking of the network, no switching off of what starts by itself, no decoys, no `check-pc`.
- A command that is over within a moment has done its work before it can be frozen.

More: [docs/ENDPOINT.md](https://github.com/UtshaBasak/Prohori/blob/v1.11.0/docs/ENDPOINT.md#linux).
