# Dashboards

The Docker stack includes Grafana with three dashboards, provisioned from files in the
repository (`pipeline/grafana/`). After `prohori pipeline up` and a replay, open
http://127.0.0.1:13000 and sign in as `admin` with the password `prohori pipeline up` generated
into `pipeline/.env` (since 1.1; printed once on a terminal). No other setup is needed. The full page is
[`docs/DASHBOARD.md`](https://github.com/UtshaBasak/Prohori/blob/main/docs/DASHBOARD.md).

> Not part of the pip package: run it from a clone.

![Overview dashboard](https://raw.githubusercontent.com/UtshaBasak/Prohori/main/docs/images/dashboard-overview.png)

| Dashboard | Shows | Reads |
|-----------|-------|-------|
| **Overview** (home page) | Events, alerts and incidents over time, rule hits, top source addresses, latest incidents | Raw tables, so it fills right after a replay |
| **Detection quality** | Rule precision, time to detect each simulated attack, detection latency, flow-model performance | dbt marts ([[Warehouse]]); build them with `dbt build --target postgres` |
| **Pipeline health** | Time since the last stored event, rows stored per minute, table sizes, dead letters | Raw tables, by when rows were stored |

- **Read-only.** Grafana logs in as its own database role, which can only `SELECT`.
- **Login (since 1.1).** Anonymous access is off; `PROHORI_GRAFANA_ANONYMOUS=true` gives anonymous
  visitors the Viewer role again, as in 1.0.
- **Local only.** Port 13000 on 127.0.0.1. The admin password is generated into `pipeline/.env`
  (git-ignored); set `PROHORI_GRAFANA_PASSWORD` to choose one.
- **No calls home.** Usage reporting, update checks and plugin downloads are off.
- **Time range.** The dashboards open on the last 30 days in UTC, and Pipeline health on the
  last 6 hours. Widen the range for older logs.
- **Tested.** CI runs every panel's query through Grafana after a replay.
