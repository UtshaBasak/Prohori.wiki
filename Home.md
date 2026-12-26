# Prohori (প্রহরী)

**A laptop-sized mini-SOC: from raw logs to detections, enriched incidents and analyst-ready
reports, with honest machine-learning evaluation and a streaming data pipeline.**

*Prohori* is Bengali for "guard". It is a defensive security-operations toolkit
written in Python that runs on a single laptop using free tools only.

> **Status: stable (v1.12.0 on [PyPI](https://pypi.org/project/prohori/) and as a
> [Docker image](https://github.com/UtshaBasak/Prohori/pkgs/container/prohori)).** `prohori demo`
> and `prohori triage` take a log file to scored incidents and shareable reports. On top of that
> core: anomaly detection ([[Anomaly Detection]]), evaluated flow models ([[Model Card]]), the
> streaming pipeline ([[Pipeline]]), warehouse models ([[Warehouse]]), dashboards
> ([[Dashboard]]), scheduled jobs ([[Orchestration]]) and an opt-in LLM analyst
> ([[LLM Analyst]]).
> On a Windows PC it also checks your protections, guards what AI coding agents do, recognises
> malware, ransomware and spyware and can freeze a program until you decide, tells what changes in the network,
> the firmware and the devices, looks back for signs of
> an attack (`prohori check-pc`) and helps when you think you were hacked (`prohori help-me`):
> [[Endpoint Defense]].
> New in v1.12.0: every rule says how it was tested, every command was tried [as a user gets it](https://github.com/UtshaBasak/Prohori/blob/v1.12.0/docs/AS_INSTALLED.md), and two rounds of a security review
> closed more than 100 holes and faults, one of which let the level `protect` stop a whole PC. **Please update,** then print `prohori guard hook-config` again and wrap your MCP servers again.
> Coming next: v2.0.0, with a [[Desktop App]], extensions for the browser and VS Code, and more. What is merged already works from a clone, such as `prohori ui`: [[Pages in the Browser]].
> See [[Quick Start]] and [[Roadmap]].

## What Prohori does

1. **Parses** web-app, web-server, Linux, Windows, network and cloud logs into one common event schema.
2. **Detects** suspicious activity with readable YAML rules and machine-learning models.
3. **Enriches** indicators such as IP addresses with geolocation and reputation data.
4. **Groups** related alerts into scored incidents mapped to MITRE ATT&CK.
5. **Reports** each incident as a shareable Markdown, HTML, JSON, CSV or PDF document.
6. **Streams and stores** events through a message queue and a warehouse for dashboards.
7. **Explains** incidents in plain language through an optional, safety-constrained LLM assistant.
8. **Defends** a Windows PC, a Linux PC and in part a Mac: a background service, a security checkup, a guard for AI coding agents, checks of links,
   downloads, extensions and packages, and a guided plan for "I think I've been hacked".

On logs, Prohori only **recommends** actions, and it never touches remote systems. On your own PC it acts
only when your policy says so or after your yes, and every containment action can be taken back.

## Start here

| If you want to... | Read |
|-------------------|------|
| Install Prohori | [[Installation]] |
| Try it out | [[Quick Start]] |
| Get help because you think you were hacked | [[Endpoint Defense]]: `prohori help-me` |
| Protect a Windows PC or guard AI coding agents | [[Endpoint Defense]] |
| Watch a Linux PC or a Mac | [[Linux and macOS]] |
| Look after several PCs together | [[Several PCs]] |
| Check packages, AI models, links and extensions | [[Supply Chain]] |
| Understand the design | [[Architecture]] |
| Write rules against log fields | [[Event Schema]] |
| Parse your logs | [[Parsers]] |
| Write detection rules | [[Detection Rules]] |
| Look up IP addresses | [[Enrichment]] |
| Understand incidents and scores | [[Incidents]] |
| Write and share reports | [[Reports]] |
| Read incidents in the browser (not released yet) | [[Pages in the Browser]] |
| Learn to read security events (not released yet) | [[Learn Mode]] |
| Use Prohori in a window, without a terminal (not released yet) | [[Desktop App]] |
| Check an address, a link or a log where you read it (not released yet) | [[Browser and VS Code]] |
| Use Prohori from Python or in a GitHub workflow (not released yet) | [[For Developers]] |
| Simulate attacks and measure the rules | [[Simulator]] |
| Get the ML datasets and see the leakage controls | [[Datasets]] |
| See how the flow models perform and fail | [[Model Card]] |
| Flag unusual source IPs in your logs | [[Anomaly Detection]] |
| Set up and test the code (outside code contributions are not accepted) | [[Development Guide]] and [[Testing]] |
| Understand the security posture | [[Security Model]] |
| Look up a term | [[Glossary]] |
| Find answers to common questions | [[FAQ]] |

## Links

- Repository: <https://github.com/UtshaBasak/Prohori>
- Design documents: [`docs/`](https://github.com/UtshaBasak/Prohori/tree/main/docs)
- Decision log: [`docs/DECISIONS.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/DECISIONS.md)
- Report a vulnerability: [SECURITY.md](https://github.com/UtshaBasak/Prohori/blob/main/SECURITY.md)
