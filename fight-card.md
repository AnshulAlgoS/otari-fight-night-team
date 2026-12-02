# Fight card: Otari Fight Night

**twin-route-then-few-shot** beat the stock team by **+61.0 points**: net repair 82.0% vs 21.0% on 50 rows (60 messy, 100 problems), preset `medium`. Generated 2026-12-02T16:22:45+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: macOS 27.2.1 (arm64)
- CPU: Apple M3
- RAM: 8 GB
- GPU: Apple M3 (unified memory)
- Ollama 0.11.11, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 21.0% | **82.0%** (+61.0) |
| Problems fixed | 42 / 100 | 89 / 100 |
| Clean cells broken | 21 | 7 |
| Cells exactly right (reference) | 65.2% | 87.5% |
| Duplicates kept | 3 | 4 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 1 |
| Rows a model lost or garbled (kept as-is) | 9 | 14 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 28 | 23 |
| Request seconds (including failures) | 545.4 | 369.6 |
| Requests | 12 | 23 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 10.9 | 42.5 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 60.0%, vendor 11.8%, amount 66.7%, category 25.0%, note 28.6%

Repair rate per column, yours: date 96.0%, vendor 82.4%, amount 95.8%, category 90.0%, note 71.4%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 23 |
| Errors | 0 | 0 |
| Prompt tokens | 17866 | 43168 |
| Completion tokens | 6643 | 4474 |
| Avg gateway latency (ms) | 45406 | 16044 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| twins-empty | qwen2.5:3b | 1 | 25 | 64.3 | 6 | 0 |
| twins-monthly | qwen2.5:3b | 1 | 7 | 4.9 | 4 | 0 |
| twins-reimbursable | qwen2.5:3b | 1 | 1 | 1.7 | 0 | 0 |
| twins-shared | qwen2.5:3b | 1 | 2 | 3.0 | 0 | 0 |
| twins-receipt | qwen2.5:3b | 1 | 4 | 7.6 | 0 | 0 |
| twins-card | qwen2.5:3b | 1 | 5 | 7.9 | 0 | 0 |
| twins-auto | qwen2.5:3b | 1 | 3 | 4.2 | 0 | 0 |
| twins-gift | qwen2.5:3b | 1 | 5 | 3.7 | 2 | 0 |
| twins-other | qwen2.5:3b | 1 | 8 | 10.5 | 1 | 0 |
| clean | qwen2.5:3b | 14 | 55 | 262.0 | 1 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| twins-empty | 1870 | 819 | 5.6% | 17.4% | ollama: 1 |
| twins-monthly | 903 | 45 | 2.0% | 1.3% | ollama: 1 |
| twins-reimbursable | 569 | 19 | 1.2% | 0.5% | ollama: 1 |
| twins-shared | 628 | 35 | 1.4% | 0.8% | ollama: 1 |
| twins-receipt | 746 | 96 | 1.8% | 2.1% | ollama: 1 |
| twins-card | 806 | 67 | 1.8% | 2.1% | ollama: 1 |
| twins-auto | 686 | 51 | 1.5% | 1.1% | ollama: 1 |
| twins-gift | 788 | 35 | 1.7% | 1.0% | ollama: 1 |
| twins-other | 985 | 125 | 2.3% | 2.8% | ollama: 1 |
| clean | 35187 | 3182 | 80.5% | 70.9% | ollama: 14 |

Most request time: **clean** (70.9%). Most tokens: **clean** (80.5%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `417ba78`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 8550
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=555001 PRESET=medium ROWS=50 make fight`. Messy file sha256 `7c2ee0fcb681`. Team file sha256 `76ac53793679`, stock `13571dac3037`.
