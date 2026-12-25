# Testing

## Principles

- Every behaviour change comes with tests.
- **No network access** in tests; external APIs are mocked.
- **Deterministic:** fixed random seeds, fixed clocks where time matters.
- **Cross-platform:** CI runs on Linux, Windows and macOS, and tests must handle CRLF line endings.

## Layout

| Directory | Contents |
|-----------|----------|
| `tests/unit/` | Fast, isolated tests per module |
| `tests/integration/` | End-to-end flows (simulator to report) |
| `tests/fixtures/` | Small synthetic inputs |
| `tests/golden/` | Expected outputs for golden-file tests (reports, CLI output) |
| `tests_live/` | What only a real machine can show: the service, containment and drills. They run on GitHub's throw-away machines, never on yours |

## Kinds of tests

| Kind | Used for |
|------|----------|
| Unit | Parsers, schema validation, rule matching, scoring, redaction |
| Property-based (Hypothesis) | Parsers never crash; the window engine is order-independent within its lateness bound |
| Golden-file | Report layouts and CLI output stay stable |
| Rule tests | Every detection rule has positive and negative fixtures; the suite fails if one is missing |
| Integration | Simulator, parse, detect, incidents, report, with ground-truth assertions |
| Endpoint | Every rule, action and undo on a made-up PC in memory (`FakeOS`), then live on GitHub's Windows and Ubuntu |
| ML | Tiny fixture datasets, leakage assertions, seed reproducibility |

## Markers

```bash
uv run pytest -m "not slow"        # skip long-running tests
uv run pytest -m integration       # only integration tests
```

Warnings are treated as errors, and coverage below 85 % fails the run.

## As a user gets it (since v1.12.0)

Tests run the code of the repository; a user gets a package. A workflow therefore installs only what is published, on fresh machines with Windows, Ubuntu and macOS, and runs every command with and
without the extras, in the Docker image and with a service. On Windows and Ubuntu it updates an old version with its data. It compares the machine before and after a removal, and on Windows does an hour of ordinary work while Prohori protects the PC. Every week the published version is tried once more.
The results are in [docs/AS_INSTALLED.md](https://github.com/UtshaBasak/Prohori/blob/v1.12.0/docs/AS_INSTALLED.md), false alarms included. [docs/RULES.md](https://github.com/UtshaBasak/Prohori/blob/v1.12.0/docs/RULES.md#how-each-rule-was-tested) says for each rule how it was tested: on simulated attacks, in a live drill, in a live test, or with examples only.
