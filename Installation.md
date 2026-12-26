# Installation

> Prohori is on PyPI: <https://pypi.org/project/prohori/>, and from 0.3.0 also a Docker image:
> `ghcr.io/utshabasak/prohori`. The latest release is 1.12.0 (PolyForm Strict License 1.0.0 since 1.1.0; 1.0.1 and earlier stay MIT).

## Requirements

- Python **3.11, 3.12, 3.13 or 3.14**
- Linux, Windows or macOS (all tested in CI)
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

## From PyPI (recommended)

```bash
pipx install "prohori[endpoint]"     # the prohori command in its own environment
prohori demo
```

or, inside a virtual environment:

```bash
pip install "prohori[endpoint]"
prohori --version
```

## As a Docker image

The same command line with the pipeline extra, for linux/amd64 and linux/arm64:

```bash
docker run --rm ghcr.io/utshabasak/prohori:latest demo
docker run --rm -v "$PWD:/data" ghcr.io/utshabasak/prohori triage /data/auth.log
```

Each release is tagged `X.Y.Z`, `X.Y` and `latest` and carries a signed provenance attestation
(`gh attestation verify oci://ghcr.io/utshabasak/prohori:1.12.0 --owner UtshaBasak`). From 1.0.1 the
wheel and sdist on the [GitHub release](https://github.com/UtshaBasak/Prohori/releases) are attested
too: `gh attestation verify prohori-1.12.0-py3-none-any.whl --owner UtshaBasak`. From 1.1 each
release also has signed CycloneDX SBOMs of the package and the image; add
`--predicate-type https://cyclonedx.org/bom` to check them.

## From source

Use this to work on Prohori or to run the commands that use the sample files in the repository.

```bash
git clone https://github.com/UtshaBasak/Prohori.git
cd Prohori
uv sync
uv run prohori --version
```

With plain pip:

```bash
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows:     .venv\Scripts\activate
pip install -e .
prohori --version
```

## Optional extras

The base install is deliberately small. Heavy dependencies are opt-in:

| Extra | Adds | Install |
|-------|------|---------|
| `geoip` | Local GeoLite2 lookups (`geoip2`) | `pip install "prohori[geoip]"` |
| `ml` | scikit-learn, pandas, pyarrow, joblib and skops for the flow models and the Isolation Forest ([[Model Card]], [[Anomaly Detection]]) | `pip install "prohori[ml]"` |
| `pipeline` | The streaming pipeline ([[Pipeline]]): DuckDB, the Kafka client (confluent-kafka) and the PostgreSQL client (psycopg) | `pip install "prohori[pipeline]"` |
| `llm` | The Gemini SDK (google-genai) for the optional LLM incident analyst | `pip install "prohori[llm]"` |
| `evtx` | Reading native Windows `.evtx` files (the `evtx` package, MIT; from 1.2) | `pip install "prohori[evtx]"` |
| `endpoint` | What protects a PC: the checkup on Windows, the service's commands, the responses ([[Endpoint Defense]]) | `pip install "prohori[endpoint]"` |
| `team` | Encrypted files of several PCs ([[Several PCs]]) | `pip install "prohori[team]"` |
| `pdf` | PDF reports ([[Reports]]) | `pip install "prohori[pdf]"` |
| `ui` | Pages in the browser and the lookup API: Starlette and uvicorn ([[Pages in the Browser]]; not released yet, from a clone it is there already) | with the next release |
| `all` | All of the above | `pip install "prohori[all]"` |

Every extra is on PyPI. `llm` installs the Gemini SDK for [[LLM Analyst]].

## Configuration and API keys

Every external service is optional; Prohori works fully offline. To use enrichment or the LLM
analyst, copy [`.env.example`](https://github.com/UtshaBasak/Prohori/blob/main/.env.example) to `.env` and fill in only the keys
you need. `.env` is git-ignored and must never be committed.
