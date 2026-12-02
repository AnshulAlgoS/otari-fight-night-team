# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

Seed 313131, `PRESET=medium`, `ROWS=50` (the scored settings). Same team also ran at 88.0% (seed 777001) and 78.4% (seed 424242) in a team-only loop, so the delta holds across seeds.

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


## 2. Team

**twin-route-then-few-shot**: one model (qwen2.5:3b, 1.93 GB), four kinds of stage, every request local through Otari.

1. **twin-route + nine twin-spotters.** A duplicated id costs all of that row's repairs, and in the stock run it was the single biggest leak (6 duplicates kept). A 3B model cannot find a repeated id in 60 rows, but it can in 3 to 17. Exact duplicates share every field, so a `route` on the `note` column always lands a twin next to its pair. Each tiny group goes to a spotter that may only answer `{"id", "drop"}`. The referee's own rule keeps the last copy, so a wrong flag on a unique row is refused and costs nothing (that is why "refused" is high on the card: those are unique rows the spotter flagged and plain code kept).
2. **clean** (batches of 4): a few-shot prompt, not rules. It shows three real input/output batches covering every date format, amount form, category synonym, swapped amount/category and junk row, plus the vendor list and vendor-to-category map from the generator. This is what lifted category from about 40% to 95% and cut broken cells to 3.
3. **check** (verify): a second pass that only changes a field that is still wrong.

What made the difference, measured on the same seed with a team-only loop: duplicates kept 6 to 0-1 (twin route), and category/vendor/amount repair (few-shot prompt). Things that lost and were dropped: one warden stage per column (60% mean, slower), a plain twin prompt without examples, and a 7B model (hung an 8 GB Mac).

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

TODO (write this yourself, in your own words)

**What did you look for in Otari (dashboard, logs, config) and not find?**

TODO (write this yourself, in your own words)

**Would you put Otari in front of your own local models after this? Why or why not?**

TODO (write this yourself, in your own words)

## 4. Video

TODO: link to your screen recording (up to 3 minutes, your own voice).
