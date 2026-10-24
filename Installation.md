# Installation

> Prohori has not been published to PyPI yet. Until the first release, install from source.

## Requirements

- Python **3.11, 3.12, 3.13 or 3.14**
- Linux, Windows or macOS
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

## From source (current)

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

## From PyPI (after the first release)

```bash
pip install prohori
```

## Optional extras

The base install is deliberately small. Heavy dependencies are opt-in:

| Extra | Adds | Install |
|-------|------|---------|
| `ml` | Machine-learning detection on network flows and log features | `pip install "prohori[ml]"` |
| `pipeline` | Streaming pipeline and warehouse clients | `pip install "prohori[pipeline]"` |
| `llm` | Optional LLM incident analyst | `pip install "prohori[llm]"` |
| `all` | All of the above | `pip install "prohori[all]"` |

The extras are declared now and filled in as each feature is released.

## Configuration and API keys

Every external service is optional; Prohori works fully offline. To use enrichment or the LLM
analyst, copy [`.env.example`](https://github.com/UtshaBasak/Prohori/blob/main/.env.example) to `.env` and fill in only the keys
you need. `.env` is git-ignored and must never be committed.
