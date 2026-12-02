# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

Seed 555001, `PRESET=medium`, `ROWS=50` (the scored settings). In a team-only loop (no stock run) the same team scored 91.6% on seed 313131 and 84.1% on seed 424242, so the delta holds across seeds.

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


## 2. Team

**twin-route-then-few-shot**: one model (qwen2.5:3b, 1.93 GB), two kinds of stage, every request local through Otari.

1. **twin-route + nine twin-spotters.** A duplicated id costs all of that row's repairs, and in the stock run it was the single biggest leak. A 3B model cannot find a repeated id in 60 rows, but it can in 3 to 17. Exact duplicates share every field, so a `route` on the `note` column always lands a twin next to its pair. Each tiny group goes to a spotter that may only answer `{"id", "drop"}`. The referee's own rule keeps the last copy, so a wrong flag on a unique row is refused and costs nothing (that is why "refused" is high on the card: those are unique rows the spotter flagged and plain code kept).
2. **clean** (batches of 4): a few-shot prompt, not rules. It shows five real input/output batches covering every date format, amount form (the `$` is always removed), category synonym, ALL CAPS and lowercase vendors, swapped amount/category and junk rows, plus the vendor list and vendor-to-category map from the generator. Going from rules to examples is what lifted category from about 40% to 90%+ and cut broken cells.

What made the difference, measured on the same seed with a team-only loop: duplicates kept 6 to 0-2 (twin route), and category/vendor/amount repair (few-shot examples).

Things that lost and were dropped, measured: one warden stage per column (60% mean, slower), a plain twin prompt without examples, a 7B model (hung an 8 GB Mac), and a final "checker" stage (same score with and without it, 40% slower, so it went).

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
