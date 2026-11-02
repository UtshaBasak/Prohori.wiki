# Roadmap

High-level release milestones. Detailed changes are recorded in the
[CHANGELOG](https://github.com/UtshaBasak/Prohori/blob/main/CHANGELOG.md).

| Release | Theme | Highlights |
|---------|-------|------------|
| **v0.1.0** | Batch core | Event schema; auth.log, web access log and JSON parsers; YAML rule engine with windows and sequences; 15 built-in rules with runbooks and ATT&CK mappings; offline-first enrichment; incidents with transparent scoring; Markdown/HTML/JSON reports; log simulator; `prohori demo` |
| **v0.2.0** | Machine learning | Leakage-controlled data preparation ([[Datasets]]), flow models with SOC metrics and a model card ([[Model Card]]), cross-dataset test, `prohori score`, anomaly detection on your logs ([[Anomaly Detection]]) |
| **v0.3.0** (released) | Data pipeline | Streaming core and lite mode with DuckDB ([[Pipeline]]), Redpanda and PostgreSQL in Docker, dbt models and data-quality checks ([[Warehouse]]), Grafana dashboards ([[Dashboard]]), Airflow jobs ([[Orchestration]]); Docker image on GitHub Packages |
| **v1.0.0** (in progress) | Analyst assistant and polish | Opt-in LLM incident analyst: providers, redaction and `explain` ([[LLM Analyst]], done); retrieval, output validation, injection tests and `ask` (done); offline evaluation against hand-written references (done); threat model; performance notes |

## Out of scope

Prohori is not a production SIEM, EDR or IPS. It does not take automatic response actions,
provide high availability or multi-tenancy, or include any offensive capability.
