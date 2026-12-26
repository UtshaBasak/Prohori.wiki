# Security Model

Prohori is a **defensive** tool. It contains no exploit code, scanners or attack tooling, and its
simulator writes log files only; it never sends network traffic.

## Logs are untrusted input

Everything Prohori reads may have been written by an attacker. The design therefore requires:

- Bounded line and field sizes; control and ANSI characters stripped.
- Safe YAML loading only; no `eval`; no pickle on untrusted data.
- Escaped output in HTML and Markdown reports; CSV formula injection neutralised.
- Timeouts on all HTTP calls; no infinite retries.
- Usernames, user agents and paths treated as data, never as instructions, including by the
  optional LLM analyst.

## Suppressions cannot hide attacks quietly

A suppressions file (1.1) can silence known-benign alerts, so it is treated like the rules: safe
YAML with limits, refused whole if anything is wrong, and every entry needs a reason, an owner
and an expiry date. An entry only silences an alert whose every event it matches, never another
alert of the same incident. Suppressed alerts are still written, counted per entry in every
output and stored in the warehouse, and expired entries warn on every run. Review the file like
code: whoever can edit it decides what the analysts do not see.

## Secrets

API keys come only from environment variables or a git-ignored `.env` file. Secrets are never
written to logs, reports or caches. Secret scanning runs in pre-commit and CI (gitleaks and
GitGuardian), and GitHub push protection is enabled.

## The Docker stack

- Ports are bound to 127.0.0.1 only, and every image is pinned by digest.
- The stages, dbt and Airflow's jobs use `prohori_app`, a database role that owns the warehouse
  and nothing else: no superuser, no new roles or databases, no server programs, no access to
  Airflow's database. Grafana reads with its own read-only role, with a query time limit.
- Database passwords never appear inside a connection URL, so any password works.
- The broker syncs to disk, so a host crash loses no message a stage has already committed.
- **Logins (since 1.1).** Grafana and Airflow ask for a login, and Redpanda accepts only
  SASL/SCRAM clients with per-user permissions: the stages may use the Prohori topics, while
  `replay`, `tail` and Airflow's jobs may only publish raw logs. The first `prohori pipeline up`
  generates every password into git-ignored `pipeline/.env` and never changes them. Not
  covered: TLS, and Redpanda's unpublished admin API.
- **SBOMs (since 1.1).** Each release carries signed CycloneDX SBOMs of the Python package's
  dependencies and of the container image.

## Model files

Flow models are skops files, read without pickle into an explicit list of types. 1.0 joblib
models load through an unpickler limited to the classes a model needs, so a file asking for
`os.system` or `eval` is refused before anything runs. Loading also checks the SHA-256 (and an
out-of-band `--sha256`) and the library versions the model was made with.

## Privacy

- Sample data is synthetic and uses documentation IP ranges.
- Private, reserved and documentation IP ranges are never sent to external enrichment services.
- Reports support redaction of usernames, emails and IP addresses.
- The LLM analyst is opt-in, off by default, and redacts incidents before sending them.

## On your own PC

- The service acts only under your policy or after your yes. It writes down what it is about to do, and every containment action can be undone, also without Prohori.
- Windows' critical processes and Microsoft Defender are never touched; no policy can change that.
- Only SYSTEM, administrators and you may talk to the service; other computers never.
- Its audit log is signed, so changed or missing records are noticed.

More: [[Endpoint Defense]].

## Pages in the browser (not released yet)

`prohori ui` needs a key on your own PC too, since every account, program and website can reach 127.0.0.1. It runs no
scripts, refuses requests under a name that is not the PC's, and sends the service nothing but five questions. The
lookup API needs a token and answers no website. See [[Pages in the Browser]].

## A second look (v1.12.0)

The code written since 1.5.0 was reviewed for security in three rounds, area by area. More than 100 holes and faults were found and repaired, with tests: no program of a user can stop the service any more by holding its
files open, undoing an agent's work never writes through a link into another folder, files in your folders cannot lead the service away or hold it up, nothing in a project folder
takes part in the start of the agent guard, and a check that could not look at everything says so. If you use the guard or the MCP proxy, print `prohori guard hook-config` again and wrap your MCP servers again after the
update: their commands changed.

## Supply chain

CodeQL, OpenSSF Scorecard, Dependabot and a committed lock file.

## Reporting a vulnerability

Use [GitHub private vulnerability reporting](https://github.com/UtshaBasak/Prohori/security/advisories/new). Details are in
[SECURITY.md](https://github.com/UtshaBasak/Prohori/blob/main/SECURITY.md). The full threat model, with the controls for each
trust boundary and the residual risks, is
[docs/THREAT_MODEL.md](https://github.com/UtshaBasak/Prohori/blob/main/docs/THREAT_MODEL.md).

## What Prohori must not do to your PC

At the level `protect` a mistake of Prohori's is a harm of its own: in a test it froze a part of Windows, and the whole PC stood still. Since v1.12.0:

- Windows' own programs are left alone, apart from script hosts and administration tools that attackers use.
- After every freeze Prohori tries whether the PC still starts programs. If not, it lets go at once.
- What honest programs do as well is asked about, not answered at once: deleting many documents, a program with a valid signature, an address on a list.
- Letting go works without the audit log and on a full disk, and what you let go is not held again without asking.

Reasons and limits: [ADR-0190](https://github.com/UtshaBasak/Prohori/blob/main/docs/DECISIONS.md). An hour of real work at this level: [AS_INSTALLED.md](https://github.com/UtshaBasak/Prohori/blob/main/docs/AS_INSTALLED.md#ordinary-work).
