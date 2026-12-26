# FAQ

**Is Prohori a SIEM replacement?**
No. It is a compact, laptop-sized toolkit for learning, small deployments and offline triage.

**Does it need paid services or the cloud?**
No. Everything works offline. Enrichment and the LLM analyst use optional free tiers.

**Will it block attackers automatically?**
On logs, no: Prohori recommends actions and a human decides. On your own Windows or Linux PC the Prohori service can act (on a Mac it can do little), but
only under a policy you put into force or after your yes, and every containment action can be taken back. See [[Endpoint Defense]].

**I think I've been hacked. Can Prohori help?**
Yes. `prohori help-me` says what to do, in order and in plain words, in English or Bangla, and whom to call. It is
general advice from public guidance; if you are in doubt, ask a professional or somebody you trust.

**Does it protect me from ransomware?**
Partly, on Windows with the service and Sysmon (since v1.6.0), and on Linux (since v1.11.0). Decoy files give away a program that changes one file after the other, your policy
can freeze it, and the vault keeps older versions of the folders you name. Some files are lost before it is frozen, so keep a backup that
is not connected to the PC. Leave Microsoft Defender on.

**Does Prohori watch me through the camera or read my passwords?**
No. It reads Windows' own notes of which program used the camera or microphone, and Windows' record of which program read a password
file. It opens neither (since v1.7.0).

**Does it work on Linux and on a Mac?**
The log tools work everywhere. Since v1.8.0 the service also watches a Linux PC, and `prohori checkup` reads Linux and macOS. Since v1.11.0 it does on
Linux most of what it does on Windows, and a small service watches a Mac. See [[Linux and macOS]].

**Do I have to write a policy?**
Not any more, since v1.9.0: `prohori policy init --level watch|ask|protect` puts a ready-made one into force, and `prohori policy show` explains it.

**A web page asked me to press Windows+R and paste something. What now?**
Do not do it: no real page asks for that. If you did, take the PC off the internet and run `prohori help-me program`. Since v1.10.0, Prohori's service tells you when such a
command is put into the Run window.

**May I open this attachment?**
Save it without opening it and run `prohori file check FILE`; for a whole mail, save it as `.eml` and run `prohori mail check MAIL.eml`. Prohori looks into it without
opening it and says what is odd. "Nothing found" is no promise that a file is harmless.

**Does the password check send my password anywhere?**
No. Without `--online` nothing is sent at all. With it, five of the 40 characters of the password's fingerprint are sent, which fit several hundred known passwords; the comparison
happens on your PC.

**How do I know that it works on my PC?**
`prohori drill pc` does three harmless things that look like an attack and shows how soon Prohori alerts (since v1.8.0).

**Does the simulator attack anything?**
No. It writes log lines to files and never touches a network. All addresses come from
documentation ranges.

**Is the rule format Sigma?**
It is inspired by Sigma but is a smaller, documented format with thresholds and sequences. It does
not claim Sigma compatibility.

**Why might the machine-learning numbers be lower than in some papers?**
Prohori removes duplicates and identifier columns, fits transforms on training data only, freezes
thresholds before testing and reports cross-dataset results. Honest numbers are usually lower.

**Can others see the pages of `prohori ui`?**
No. They answer on your PC only, and only to a browser that opened the link with the key. Other accounts of the PC and
websites you visit get nothing. It is not released yet; see [[Pages in the Browser]].

**Does my data get sent to an LLM?**
Only if you explicitly enable the analyst, and incidents are redacted first.

## Is there an app without a terminal?

It is built and comes with v2.0.0, for Windows, Mac and Linux: [[Desktop App]].
