# Notifications

`prohori notify` sends incidents where analysts work: a signed JSON webhook, Slack or email.
`prohori triage --notify` and the lite pipeline (`prohori pipeline replay|tail|run --notify`)
send each incident as it is built. Nothing is sent unless a channel is configured.

```bash
uv run prohori notify samples/incidents/INC-50346218c2074354.json --dry-run   # what would be sent
uv run prohori notify samples/incidents/INC-50346218c2074354.json             # send it
uv run prohori triage auth.log --year 2026 --notify                           # triage and notify
```

## Channels

| Channel | Settings | What it gets |
|---------|----------|--------------|
| `webhook` | `PROHORI_NOTIFY_WEBHOOK_URL`, `PROHORI_NOTIFY_WEBHOOK_SECRET` | A JSON document, signed with HMAC-SHA256 (`X-Prohori-Signature`) |
| `slack` | `PROHORI_NOTIFY_SLACK_URL` | A plain-text message through an incoming webhook |
| `email` | `PROHORI_NOTIFY_SMTP_HOST`, `PROHORI_NOTIFY_EMAIL_FROM`, `PROHORI_NOTIFY_EMAIL_TO` | A plain-text email over TLS |

Settings come from the environment or `.env`, never from command-line flags. See `.env.example`.

## What is sent, and what is not

- A short summary: id, title, severity, score, times, the summary text, the rules and ATT&CK
  techniques, and up to five recommended actions. The timeline is never sent: it carries text
  an attacker controls.
- Accounts are replaced by pseudonyms by default (`PROHORI_NOTIFY_REDACT=accounts`; `all` also
  hides IP addresses). If an original value would remain, nothing is sent for that incident.
- Only incidents at or above `PROHORI_NOTIFY_MIN_SEVERITY` (default `high`) are sent.
- Slack messages cannot format text, make links or mention `@channel`; link previews are off.
- https only, redirects never followed, email only over TLS.

## Once per incident

A small SQLite file records what went where. Each incident goes to each channel once (`--again`
sends it anyway), and at most `PROHORI_NOTIFY_MAX_PER_HOUR` (default 20) notifications go to a
channel per hour. Failed deliveries are tried three times and then reported; a failed
notification never stops the pipeline.

## From the service on your PC

**Coming in v1.9.0.** The background service sends the messages it shows on the screen to the same channels, once an administrator puts a `notify.env` with these
settings into the folder of its keys. Program names, rule and time are sent; no user name, folder or command line.
`prohori service test-message` tries every channel.

## Limits

- The Docker stack does not notify yet; use the lite pipeline or `triage --notify`.
- Deliveries are synchronous, and incidents over the hourly limit are dropped, not queued.
- Tested with fake servers that follow the documented interfaces, not against live services.

Details, including how to check the webhook signature:
[docs/NOTIFY.md](https://github.com/UtshaBasak/Prohori/blob/main/docs/NOTIFY.md).
