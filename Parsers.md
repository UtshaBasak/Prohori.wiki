# Parsers

Parsers turn raw log lines into [[Event Schema]] events. The full reference is
[`docs/PARSERS.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/PARSERS.md).

| Parser | Use it for | Notes |
|--------|------------|-------|
| `auth_log` | Linux `auth.log` / `secure` | sshd logins and failures, invalid users, disconnects, `pam_unix`, sudo. Pass `--year` and `--timezone` for traditional syslog timestamps |
| `access_log` | nginx and Apache access logs | Combined or common format, or a custom regular expression. Query strings go to `extra.query` |
| `app_json` | Application security events (JSON Lines) | `time`, `event.action`, `source.ip`, `user`, `http.route` and so on |
| `generic_json` | Any other JSON Lines | Needs a YAML mapping file (`--mapping`) |
| `suricata_eve` | Suricata `eve.json` (from 1.2) | Alert, http, dns, tls, ssh and flow records. Alert severity 1/2/3+ becomes high/medium/low; http records become web requests, so the web rules apply |
| `zeek_conn` | Zeek `conn.log` (from 1.2) | Tab-separated with a `#fields` header, or Zeek JSON. Outcome from `conn_state`, direction from `local_orig`/`local_resp` |
| `windows_security` | Windows Security events (from 1.2) | Winlogbeat, NXLog or PowerShell JSON, evtx_dump JSON, event XML; native `.evtx` with the `evtx` extra. Sign-ins (4624, 4625), logoffs, special privileges, account and group changes, lockouts, a cleared log |
| `sysmon` | Sysmon (from 1.2) | The same layouts as `windows_security`, which reads Sysmon events too: process creation, network connections, image loads, remote threads, process access, files, registry, DNS |
| `journald` | The systemd journal (from 1.2) | `journalctl -o json`; sshd, sudo and PAM messages read exactly as in `auth.log`, so they give the same alerts |
| `azure_activity` | Azure Activity Logs (from the next release) | Storage or Event Hubs exports (`{"records": [...]}`) and Log Analytics `AzureActivity` rows: operation, result, caller, address, subscription |
| `entra_id` | Microsoft Entra ID (from the next release) | Sign-in, audit and risk-detection records from diagnostic-settings exports or Log Analytics; sign-ins count as sign-ins for the built-in rules |
| `auditd` | Linux audit log (from the next release) | `audit.log` records, one event per record with its system call's context; EXECVE arguments decoded |
| `gcp_audit` | Google Cloud audit logs (from the next release) | Cloud Audit Logs entries from Cloud Storage, Pub/Sub or `gcloud logging read --format=json`: service, method, caller, address, project |
| `cloudtrail` | AWS CloudTrail (from 1.2) | Trail files as CloudTrail writes them to S3 (`{"Records": [...]}`, gzip), Event history from `aws cloudtrail lookup-events`, CloudWatch Logs or EventBridge. Caller, address, user agent, service and call (`aws.iam.create_access_key`), error code (every denial as `access_denied`), region and account |

From 1.2 every log command also reads **gzip-compressed** files and standard input as they are
(recognised by content, not the file name), and reads CloudTrail files record by record with
bounded memory; a record longer than a line is shortened, keeping what the rules read.

From the next release `windows_security` also reads PowerShell script block (4104) and module
(4103) logging, the System log's service installs (7045) and cleared logs (104), and Sysmon for
Linux (also as XML inside syslog lines); CloudTrail keeps the bucket, object and function of S3
and Lambda data events.

Both network parsers keep a connection in the same `extra` fields (`destination_ip`,
`destination_port`, `bytes_out`, `bytes_in`, `duration`, ...) and date it at its last packet.
Sensors write a connection only after its idle timeout, so run `detect` on sensor logs with
`--lateness 15m`.

## Choosing a parser

`prohori parse` detects the format from the first lines. Detection never picks `generic_json` on
its own because that needs a mapping file. In scripts, pass `--parser` explicitly.

## What happens to bad lines

Nothing crashes. Every line is counted as an event, skipped (well-formed but not relevant),
blank or an error. The summary shows the counts and the first error examples with line numbers.
Lines longer than 16,384 characters are errors and are never fully loaded into memory.

## Traditional syslog timestamps

Lines like `Oct 24 13:50:12 web01 sshd[1]: ...` carry no year or timezone.

- `--year` is the year of the first line; without it, Prohori uses the file's modification date.
- The year advances automatically at New Year (December to January).
- `--timezone` (for example `Asia/Dhaka`) defaults to `UTC`.
- When daylight saving time ends and an hour repeats (01:00-01:59 in New York on the first
  Sunday of November), lines from the second pass are placed after the first pass, so none are
  dropped as late (from 1.1). `prohori parse` counts them as "times in the repeated DST hour".

When sshd logs a host name instead of an address (`UseDNS yes`), the name goes into
`source.host` (from 1.1), and the SSH and brute-force rules count attacks by it.

Recent distributions write ISO timestamps with offsets, which need neither option.

## Generic JSON mapping example

```yaml
log_source: payments-api
timestamp: {field: ts, format: "%Y-%m-%d %H:%M:%S", timezone: Asia/Dhaka}
fields:
  event.action: kind
  event.outcome: result
  source.ip: client.addr
  user.name: actor
constants:
  event.category: authentication
values:
  event.outcome: {ok: success, denied: failure}
extra:
  merchant: merchant.id
```
