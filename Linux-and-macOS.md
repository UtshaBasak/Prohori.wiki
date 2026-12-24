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

## What it cannot do

- Network connections, DNS lookups and file changes are not read on Linux yet, so the rules about them stay silent.
- A single program cannot be cut off the network. It can be frozen.
- A command that is over within a moment has done its work before it can be frozen.
- A Mac gets the checkup only.

More: [docs/ENDPOINT.md](https://github.com/UtshaBasak/Prohori/blob/v1.8.0/docs/ENDPOINT.md#linux).
