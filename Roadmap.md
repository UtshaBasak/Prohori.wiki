# Roadmap

High-level release milestones. Detailed changes are recorded in the
[CHANGELOG](https://github.com/UtshaBasak/Prohori/blob/main/CHANGELOG.md).

| Release | Theme | Highlights |
|---------|-------|------------|
| **v0.1.0** | Batch core | Event schema; auth.log, web access log and JSON parsers; YAML rule engine with windows and sequences; 15 built-in rules with runbooks and ATT&CK mappings; offline-first enrichment; incidents with transparent scoring; Markdown/HTML/JSON reports; log simulator; `prohori demo` |
| **v0.2.0** | Machine learning | Leakage-controlled data preparation ([[Datasets]]), flow models with SOC metrics and a model card ([[Model Card]]), cross-dataset test, `prohori score`, anomaly detection on your logs ([[Anomaly Detection]]) |
| **v0.3.0** (released) | Data pipeline | Streaming core and lite mode with DuckDB ([[Pipeline]]), Redpanda and PostgreSQL in Docker, dbt models and data-quality checks ([[Warehouse]]), Grafana dashboards ([[Dashboard]]), Airflow jobs ([[Orchestration]]); Docker image on GitHub Packages |
| **v1.0.0** (released) | Analyst assistant and polish | Opt-in LLM incident analyst ([[LLM Analyst]]): providers, redaction, `explain` and `ask`, retrieval, output validation, injection tests and an offline evaluation; [threat model](https://github.com/UtshaBasak/Prohori/blob/main/docs/THREAT_MODEL.md); [performance notes](https://github.com/UtshaBasak/Prohori/blob/main/docs/PERFORMANCE.md); macOS in CI |
| **v1.0.1** (released) | Review fixes | Stricter redaction (enrichment data, any letter case) and LLM answer checks, parser and output-path robustness, no partial incidents on stack shutdown, safe Airflow parameters, signed provenance for the release files |
| **v1.1.0** (released) | Hardening | New licence (PolyForm Strict); evasion-resistant per-account sign-in rules with a before-and-after score; deterministic stream rebuilds; warehouse and broker hardening; model files without pickle and a stricter validation split; a cross-dataset generalisation study; logins for the Docker stack and SBOMs; suppressions and allow-lists ([[Detection Rules]]) |
| **v1.2.0** (released) | More log sources | Done so far: Suricata `eve.json` and Zeek `conn.log` parsers with six network rules; Windows Security events (including native `.evtx`) and the systemd journal, with six Windows rules and a Windows simulator scenario; Sysmon and host-activity fields (process, file, registry, destination, DNS) with four host rules and a workstation-intrusion scenario; AWS CloudTrail and gzip input with eight cloud rules and an AWS-account scenario; a Sigma rule importer ([[Parsers]], [[Detection Rules]], [[Simulator]], [[Event Schema]]). |
| **v1.3.0** (released) | Analysis | Offline threat-intel blocklists ([[Enrichment]]); impossible travel and per-account baselines ([[Incidents]], [[Simulator]]); Azure and Google Cloud audit logs, more cloud rules, PowerShell and Linux process logs, more of Sigma ([[Parsers]], [[Detection Rules]]); password spraying caught by failures no success follows; Entra ID and Linux audit logs ([[Parsers]]); local (Ollama) and OpenAI-compatible LLM providers ([[LLM Analyst]]); PDF reports ([[Reports]]) and alert forwarding to a webhook, Slack or email ([[Notifications]]) |
| **v1.3.0** (released) | The first endpoint release | A Windows background service, installed and removed with `prohori service`, reading live Windows events and Sysmon in observe mode; a low-latency path from event to decision; a response engine with an undo journal and a recovery script; a tamper-evident audit log; `prohori checkup` with 30 checks and 21 undoable fixes, run daily by the service with alerts when a protection is switched off ([[Endpoint Defense]]) |
| **v1.4.0** (released) | The AI agent guard | Approval rules, undoable deletes and sessions, MCP checks, network limits for agents, a published attack benchmark ([[Endpoint Defense]]) |
| **v1.5.0** (released) | Before, during and after | Checks of links, messages, downloads, browser extensions, packages and AI model files; `prohori check-pc` ("Has my PC been hacked?") and `prohori help-me` ("I think I've been hacked"), in English and Bangla ([[Endpoint Defense]], [[Supply Chain]]) |
| **v1.6.0** (released) | Malware and ransomware | Rules on how programs are started, what scripts do, injection, spreading and taking orders; holding a program until you decide; decoy files and a vault against ransomware; what starts by itself; limits for programs; a fix for a hole in the service ([[Endpoint Defense]]) |
| **v1.7.0, v1.8.0** (in progress) | The other defenses | v1.7.0: spyware, network, boot and device defenses. v1.8.0: correlation, drills, evidence bundles for small teams, Linux |
| **v2.0.0** (planned) | The final product | A desktop security assistant, web UI, learn mode, package-manager installs, VS Code and browser extensions, a documentation website and a GitHub Action |

## Out of scope

Prohori is not a production SIEM, EDR or IPS. It does not take automatic response actions,
provide high availability or multi-tenancy, or include any offensive capability.
