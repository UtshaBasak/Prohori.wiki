# Several PCs without a server

> Since v1.8.0. For a small office or a family with a few PCs: Windows, and since v1.11.0 Linux and Macs too. The full guide is
> [docs/TEAM.md](https://github.com/UtshaBasak/Prohori/blob/v1.12.0/docs/TEAM.md).

Somebody who tries one common password on several PCs stays below what is suspicious on any of them. Put together, it shows. Each PC writes a sealed
file, one laptop reads all of them. Prohori sends nothing; the files travel on a USB stick or through a shared folder.

```powershell
pip install "prohori[team]"
prohori team new-key team.key                                                  # once, on the laptop that reads
prohori team collect --key E:\team.key --name reception -o E:\reception.prohori  # on each PC, as administrator
prohori team report E:\reception.prohori E:\office.prohori --key team.key -o team # on the laptop
prohori team word amina --key team.key                                         # which code word stands for amina
```

**Since v1.11.0:** Linux PCs and Macs as well. They give their sign-ins over SSH and uses of `sudo`.

- **Names become code words** (accounts, PCs, email addresses). Addresses on the internet stay, since nothing could be joined without them.
- **The files are encrypted and signed** with the key. Whoever has the key can read them, so keep it apart from the files.
- **An administrator of a PC** can change its logs before they are collected. A signature shows who sealed them, not that they are true.
