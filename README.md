# uptimekit

Uptime checks for a handful of services without running a monitoring server. You list your targets in a JSON file, run `check` from cron, and it appends results to a JSONL file. `report` turns that history into availability, latency and incidents, and `status-page` renders a static HTML page. Pure Python, no dependencies.

It pairs with my [sre-toolkit](https://github.com/midya8/sre-toolkit), which handles the error budget and alert side.

## Setup

```json
[
  {"name": "api", "kind": "http", "url": "https://api.example.com/health", "keyword": "ok"},
  {"name": "postgres", "kind": "tcp", "host": "db.internal", "port": 5432},
  {"name": "web-tls", "kind": "tls", "host": "example.com", "port": 443, "min_days": 14}
]
```

Three probe types: HTTP (status code, optional body keyword), TCP connect, and TLS certificate expiry. `max_latency_ms` turns a slow-but-working check into a failure. Add `"slo": 99.9` to a target if you want budget tracking.

## Usage

```bash
python -m uptimekit check --config examples/targets.json
python -m uptimekit report --window 24h
python -m uptimekit report --window 7d --trend          # per-day strip, gaps stay visible
python -m uptimekit report --window 24h --compare       # vs the previous 24h
python -m uptimekit report --incidents --threshold 2 --fail-open
python -m uptimekit report --config examples/targets.json --fail-slo
python -m uptimekit status-page --out status.html
python -m uptimekit watch --config targets.json --interval 300   # if you don't have cron
python -m uptimekit compact --keep 30d
```

`check` exits 1 when anything fails, so a plain cron line works as an alert:

```cron
*/5 * * * * cd /opt/uptime && python -m uptimekit check --config targets.json || echo "uptime check failed" | mail -s uptime oncall@example.com
```

## Notes

Availability here is successful checks divided by total checks, not time-weighted uptime, so it depends on how often you probe. An incident opens after N consecutive failures (default 1, set with `--threshold`) and closes on the next success. There's no notification system; that's left to cron, CI, or whatever you wrap it in. An example status page is in `examples/status.html`.

Tests: `python -m unittest discover -s tests`. The probe tests start a local HTTP server, so if you're behind a proxy set `NO_PROXY=127.0.0.1,localhost`.
