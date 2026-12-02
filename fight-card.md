# Fight card: Otari Fight Night

**twin-route-then-few-shot** beat the stock team by **+51.5 points**: net repair 78.9% vs 27.4% on 50 rows (62 messy, 95 problems), preset `medium`. Generated 2026-12-02T15:10:21+00:00.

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
| Net repair | 27.4% | **78.9%** (+51.5) |
| Problems fixed | 33 / 95 | 78 / 95 |
| Clean cells broken | 7 | 3 |
| Cells exactly right (reference) | 65.6% | 89.2% |
| Duplicates kept | 6 | 2 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 13 | 11 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 15 | 43 |
| Request seconds (including failures) | 238.2 | 289.7 |
| Requests | 14 | 35 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 14.2 | 40.9 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 60.0%, vendor 0.0%, amount 53.3%, category 23.8%, note 28.6%

Repair rate per column, yours: date 90.0%, vendor 72.7%, amount 80.0%, category 95.2%, note 42.9%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 14 | 35 |
| Errors | 0 | 0 |
| Prompt tokens | 20007 | 48338 |
| Completion tokens | 7148 | 7088 |
| Avg gateway latency (ms) | 16965 | 8241 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| twins-empty | qwen2.5:3b | 1 | 15 | 9.8 | 0 | 0 |
| twins-monthly | qwen2.5:3b | 1 | 3 | 1.2 | 2 | 0 |
| twins-reimbursable | qwen2.5:3b | 1 | 4 | 1.8 | 1 | 0 |
| twins-shared | qwen2.5:3b | 1 | 16 | 9.6 | 1 | 0 |
| twins-receipt | qwen2.5:3b | 1 | 3 | 1.7 | 1 | 0 |
| twins-card | qwen2.5:3b | 1 | 3 | 1.3 | 1 | 0 |
| twins-auto | qwen2.5:3b | 1 | 10 | 5.0 | 2 | 0 |
| twins-gift | qwen2.5:3b | 1 | 3 | 2.0 | 0 | 0 |
| twins-other | qwen2.5:3b | 1 | 5 | 2.6 | 1 | 0 |
| clean | qwen2.5:3b | 13 | 52 | 134.9 | 1 | 0 |
| check | qwen2.5:3b | 13 | 52 | 119.9 | 1 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| twins-empty | 1350 | 211 | 2.8% | 3.4% | ollama: 1 |
| twins-monthly | 682 | 19 | 1.3% | 0.4% | ollama: 1 |
| twins-reimbursable | 756 | 35 | 1.4% | 0.6% | ollama: 1 |
| twins-shared | 1437 | 227 | 3.0% | 3.3% | ollama: 1 |
| twins-receipt | 686 | 35 | 1.3% | 0.6% | ollama: 1 |
| twins-card | 685 | 19 | 1.3% | 0.4% | ollama: 1 |
| twins-auto | 1080 | 115 | 2.2% | 1.7% | ollama: 1 |
| twins-gift | 679 | 51 | 1.3% | 0.7% | ollama: 1 |
| twins-other | 776 | 61 | 1.5% | 0.9% | ollama: 1 |
| clean | 22308 | 3260 | 46.1% | 46.6% | ollama: 13 |
| check | 17899 | 3055 | 37.8% | 41.4% | ollama: 13 |

Most request time: **clean** (46.6%). Most tokens: **clean** (46.1%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `417ba78`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 8006
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=313131 PRESET=medium ROWS=50 make fight`. Messy file sha256 `e7b11208ce0a`. Team file sha256 `a914d3effd84`, stock `13571dac3037`.
