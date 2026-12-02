# Submission

Fill this in, commit it to your public repo, and link the repo on DoraHacks. Your email address
goes in the DoraHacks form, not here: this file is public.

## 1. Fight card

Seed 909091, `PRESET=medium`, `ROWS=50` (the scored settings). This seed was never used while tuning. In a team-only loop (no stock run) the same team scored 91.0% (seed 555001), 89.5% (seed 313131) and 89.8% (seed 424242), so the result holds across seeds.

**twin-two-rounds-few-shot** beat the stock team by **+45.8 points**: net repair 92.6% vs 46.8% on 50 rows (60 messy, 94 problems), preset `medium`. Generated 2026-12-02T17:46:47+00:00.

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
| Net repair | 46.8% | **92.6%** (+45.8) |
| Problems fixed | 49 / 94 | 87 / 94 |
| Clean cells broken | 5 | 0 |
| Cells exactly right (reference) | 74.0% | 97.2% |
| Duplicates kept | 5 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 19 | 11 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 6 | 85 |
| Request seconds (including failures) | 517.8 | 405.8 |
| Requests | 12 | 31 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 24.2 | 48.0 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 70.0%, vendor 17.6%, amount 58.8%, category 60.9%, note 14.3%

Repair rate per column, yours: date 96.7%, vendor 94.1%, amount 100.0%, category 82.6%, note 85.7%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 31 |
| Errors | 0 | 0 |
| Prompt tokens | 17920 | 51165 |
| Completion tokens | 6432 | 4629 |
| Avg gateway latency (ms) | 43098 | 13056 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| twins-empty | qwen2.5:3b | 1 | 19 | 28.8 | 0 | 0 |
| twins-monthly | qwen2.5:3b | 1 | 3 | 4.2 | 0 | 0 |
| twins-reimbursable | qwen2.5:3b | 1 | 7 | 4.5 | 4 | 0 |
| twins-shared | qwen2.5:3b | 1 | 4 | 11.1 | 0 | 0 |
| twins-receipt | qwen2.5:3b | 1 | 6 | 8.5 | 0 | 0 |
| twins-card | qwen2.5:3b | 1 | 1 | 1.8 | 0 | 0 |
| twins-auto | qwen2.5:3b | 1 | 5 | 4.9 | 1 | 0 |
| twins-gift | qwen2.5:3b | 1 | 9 | 9.6 | 0 | 0 |
| twins-other | qwen2.5:3b | 1 | 6 | 5.9 | 1 | 0 |
| twc-groceries | qwen2.5:3b | 1 | 10 | 15.7 | 0 | 0 |
| twc-dining | qwen2.5:3b | 1 | 5 | 7.2 | 0 | 0 |
| twc-transport | qwen2.5:3b | 1 | 5 | 7.0 | 0 | 0 |
| twc-utilities | qwen2.5:3b | 1 | 4 | 7.5 | 0 | 0 |
| twc-rent | qwen2.5:3b | 1 | 6 | 8.5 | 0 | 0 |
| twc-entertainment | qwen2.5:3b | 1 | 8 | 7.5 | 4 | 0 |
| twc-health | qwen2.5:3b | 1 | 4 | 5.5 | 0 | 0 |
| twc-office | qwen2.5:3b | 1 | 7 | 9.8 | 1 | 0 |
| twc-other | qwen2.5:3b | 1 | 1 | 1.8 | 0 | 0 |
| clean | qwen2.5:3b | 13 | 50 | 256.0 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| twins-empty | 1572 | 307 | 3.4% | 7.1% | ollama: 1 |
| twins-monthly | 679 | 51 | 1.3% | 1.0% | ollama: 1 |
| twins-reimbursable | 927 | 35 | 1.7% | 1.1% | ollama: 1 |
| twins-shared | 737 | 135 | 1.6% | 2.7% | ollama: 1 |
| twins-receipt | 856 | 99 | 1.7% | 2.1% | ollama: 1 |
| twins-card | 568 | 19 | 1.1% | 0.5% | ollama: 1 |
| twins-auto | 798 | 51 | 1.5% | 1.2% | ollama: 1 |
| twins-gift | 1028 | 99 | 2.0% | 2.4% | ollama: 1 |
| twins-other | 839 | 61 | 1.6% | 1.4% | ollama: 1 |
| twc-groceries | 1078 | 163 | 2.2% | 3.9% | ollama: 1 |
| twc-dining | 789 | 83 | 1.6% | 1.8% | ollama: 1 |
| twc-transport | 799 | 83 | 1.6% | 1.7% | ollama: 1 |
| twc-utilities | 736 | 67 | 1.4% | 1.8% | ollama: 1 |
| twc-rent | 864 | 99 | 1.7% | 2.1% | ollama: 1 |
| twc-entertainment | 977 | 67 | 1.9% | 1.9% | ollama: 1 |
| twc-health | 743 | 67 | 1.5% | 1.4% | ollama: 1 |
| twc-office | 905 | 113 | 1.8% | 2.4% | ollama: 1 |
| twc-other | 572 | 19 | 1.1% | 0.4% | ollama: 1 |
| clean | 35698 | 3011 | 69.4% | 63.1% | ollama: 13 |

Most request time: **clean** (63.1%). Most tokens: **clean** (69.4%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `417ba78`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 9388
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=909091 PRESET=medium ROWS=50 make fight`. Messy file sha256 `695788b5ece5`. Team file sha256 `7466726d600e`, stock `13571dac3037`.


## 2. Team

**twin-two-rounds-few-shot**: one model (qwen2.5:3b, 1.93 GB), two kinds of stage, every request local through Otari.

1. **Two rounds of twin-spotters.** A duplicated id costs all of that row's repairs, and in the stock run it was the single biggest leak (5 to 6 duplicates kept). A 3B model cannot find a repeated id in 60 rows, but it can in 3 to 17. Exact duplicates share every field, so a `route` always lands a twin next to its pair. Round 1 routes on `note`, round 2 on `category`: different groups, so a twin missed in one grouping is caught in the other. Each tiny group goes to a spotter that may only answer `{"id", "drop"}`. The referee's own rule keeps the last copy, so a wrong flag on a unique row is refused and costs nothing (that is why "refused" is high on the card: those are unique rows the spotter flagged and plain code kept). Duplicates kept: 5 to 6 for stock, 0 to 2 for this team.
2. **clean** (batches of 4): a few-shot prompt, not rules. It shows six real input/output batches covering every date format, amount form (the `$` is always removed), category synonym, ALL CAPS and lowercase vendors, swapped amount/category and every kind of junk row, plus the vendor list and vendor-to-category map from the generator. Going from rules to examples is what lifted category from about 40% to 90%+ and brought broken cells to 0 to 2.

What made the difference, measured on the same seed with a team-only loop: duplicates kept 6 to 0-2 (twin rounds), and category/vendor/amount repair (few-shot examples).

Things that lost and were dropped, measured: one warden stage per column (60% mean, slower), a plain twin prompt without examples, a 7B model (hung an 8 GB Mac), a final "checker" stage (same score with and without it, 40% slower, so it went), and junk examples inside the twin prompt (they made the spotter rewrite cells).

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

On an 8 GB M3 Mac the main problem was memory, not Otari. I tried a 7B model (qwen2.5:7b) as a cleaner; pulling and running it pushed the machine into swap and froze the Mac for about an hour. To reproduce: `ollama pull qwen2.5:7b`, set it as the model in a `team.yml`, run `make fight` on 8 GB. I went back to the 3B model. A full scored `make fight` also takes 20 to 25 minutes on this machine, so I could only test a few ideas per hour; I wrote my own team-only harness (no stock run) to iterate faster. Also, after an OS update restart, Docker, Ollama and Otari were all down and the earlier run folders were gone, and I had to bring everything up again by hand.

**What did you look for in Otari (dashboard, logs, config) and not find?**

A per-stage view of what each stage actually changed. The fight card shows rows lost or garbled per stage, but not which cells a stage fixed or broke, so I wrote my own diff script to find that out. I also wanted the "refused" count explained next to the number: my team shows 85 refused, which is just the referee refusing drop flags on unique rows, and it looks like an error until you read the code. And I looked for a clear note in the config docs on how `route` keys match (exact stripped values, `*` as catch-all, no route inside a route), which I had to learn by trial.

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes, for routing and visibility. One endpoint in front of Ollama, a team file I can change without touching code, per-key usage and latency in the gateway log, and route stages that let a 3B model work on tiny, well-chosen groups of rows were what moved my score from about 44% to about 93%. What would stop me from using it for something bigger is the lack of per-stage quality feedback: I could see cost and time per stage but had to build the quality measurement myself.

## 4. Video

https://youtu.be/sdkkzZZC2f4

Screen recording and voice are my own (about 3 minutes). The intro and chart slides are motion graphics rendered from a script. The live demo in the video is a 20-row run (seed 611415: 97.1% vs 52.9%); the scored run is the 50-row card in section 1.
