# Learn mode

> **Not released yet.** It comes with the next release and works from a clone of the repository.

16 short labs on made-up data teach to read security events: guessed passwords, a scan of a website, an account that was
taken over, ransomware, a false mail, an AI helper that goes wrong. Nothing is attacked and nothing is sent anywhere.

```bash
uv run prohori ui                          # the page Learn, or in the terminal:
uv run prohori learn list
uv run prohori learn start ssh-guessing
```

Each lab tells a story, gives you a file and asks two or three questions. A question gives three points; a wrong answer
or a hint costs one. Every answer is explained, and a finished lab names the rules, the MITRE ATT&CK techniques and the
first steps to take. Your progress stays on your PC; `prohori learn reset` forgets it.
