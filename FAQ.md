# FAQ

**Is Prohori a SIEM replacement?**
No. It is a compact, laptop-sized toolkit for learning, small deployments and offline triage.

**Does it need paid services or the cloud?**
No. Everything works offline. Enrichment and the LLM analyst use optional free tiers.

**Will it block attackers automatically?**
On logs, no: Prohori recommends actions and a human decides. On your own Windows PC the Prohori service can act, but
only under a policy you write or after your yes, and every containment action can be taken back. See [[Endpoint Defense]].

**I think I've been hacked. Can Prohori help?**
Yes. `prohori help-me` says what to do, in order and in plain words, in English or Bangla, and whom to call. It is
general advice from public guidance; if you are in doubt, ask a professional or somebody you trust.

**Does the simulator attack anything?**
No. It writes log lines to files and never touches a network. All addresses come from
documentation ranges.

**Is the rule format Sigma?**
It is inspired by Sigma but is a smaller, documented format with thresholds and sequences. It does
not claim Sigma compatibility.

**Why might the machine-learning numbers be lower than in some papers?**
Prohori removes duplicates and identifier columns, fits transforms on training data only, freezes
thresholds before testing and reports cross-dataset results. Honest numbers are usually lower.

**Does my data get sent to an LLM?**
Only if you explicitly enable the analyst, and incidents are redacted first.
