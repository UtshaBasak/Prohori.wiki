# LLM Analyst

`prohori explain INCIDENT` asks a large language model to explain an incident: summary, why it
matters, evidence, next steps and caveats. The full page is
[`docs/LLM_ANALYST.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/LLM_ANALYST.md).

> Not released yet: run it from a clone (`uv sync --extra llm`).

- **Off by default.** With `PROHORI_LLM_PROVIDER=none` (the default), nothing is sent and the
  command says so.
- **Check before you send.** `--show-payload` prints exactly what would be sent, and sends
  nothing.
- **Redacted.** Account names, ids and emails become pseudonyms; `--mask-ips` hides addresses
  too. Event descriptions from the logs are never sent. If a replaced value would still be
  sent, nothing is sent.
- **Free-tier terms.** On Gemini's free tier, Google may use what is sent to improve its
  products. Prohori reminds you on every free-tier request.
- **Never stuck.** If the model cannot answer (no key, daily budget or rate limit reached,
  timeout, blocked answer), you get a local summary and a note saying why.

```bash
uv sync --extra llm
uv run prohori explain samples/incidents/INC-ee7c8818fbb34989.json --show-payload
# with PROHORI_LLM_PROVIDER=gemini and GEMINI_API_KEY in .env:
uv run prohori explain samples/incidents/INC-ee7c8818fbb34989.json
```

| Setting | Default |
|---------|---------|
| `PROHORI_LLM_PROVIDER` | `none` (`mock`, `gemini`) |
| `PROHORI_LLM_MODEL` | `gemini-3.5-flash-lite` |
| `PROHORI_LLM_DAILY_REQUESTS` | `20` |
| `PROHORI_LLM_MASK_IPS` | `false` |
