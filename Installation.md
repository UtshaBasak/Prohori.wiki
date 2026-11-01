# Installation

> Prohori is on PyPI: <https://pypi.org/project/prohori/>, and from 0.3.0 also a Docker image:
> `ghcr.io/utshabasak/prohori`. The latest release is 0.3.0.

## Requirements

- Python **3.11, 3.12, 3.13 or 3.14**
- Linux or Windows (tested in CI); macOS should work but is not tested
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

## From PyPI (recommended)

```bash
pipx install prohori        # the prohori command in its own environment
prohori demo
```

or, inside a virtual environment:

```bash
pip install prohori
prohori --version
```

## As a Docker image

The same command line with the pipeline extra, for linux/amd64 and linux/arm64:

```bash
docker run --rm ghcr.io/utshabasak/prohori:latest demo
docker run --rm -v "$PWD:/data" ghcr.io/utshabasak/prohori triage /data/auth.log
```

Each release is tagged `X.Y.Z`, `X.Y` and `latest` and carries a signed provenance attestation
(`gh attestation verify oci://ghcr.io/utshabasak/prohori:0.3.0 --owner UtshaBasak`).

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
| `ml` | scikit-learn, pandas, pyarrow and joblib for the machine-learning track (dataset preparation now, models next) | `pip install "prohori[ml]"` |
| `pipeline` | The streaming pipeline ([[Pipeline]]): DuckDB, the Kafka client (confluent-kafka) and the PostgreSQL client (psycopg) | `pip install "prohori[pipeline]"` |
| `llm` | Optional LLM incident analyst | `pip install "prohori[llm]"` |
| `all` | All of the above | `pip install "prohori[all]"` |

`llm` is declared now and filled in when that feature is released. The `pipeline` extra is on
`main` and reaches PyPI with v0.3.0.

## Configuration and API keys

Every external service is optional; Prohori works fully offline. To use enrichment or the LLM
analyst, copy [`.env.example`](https://github.com/UtshaBasak/Prohori/blob/main/.env.example) to `.env` and fill in only the keys
you need. `.env` is git-ignored and must never be committed.
