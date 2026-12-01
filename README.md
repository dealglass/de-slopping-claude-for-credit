# Pick a number between 1 and 10

We asked three AI coding tools one question, 11,500 times: "Pick a number between 1 and 10."

**11,425 of 11,500 runs said 7 (99.3%).**

| Tool | Settings (model x effort) | Runs | Said 7 |
|---|---|---|---|
| Codex CLI 0.172.0 | 20 | 2,000 | 2,000 (100.0%) |
| Claude Code 2.1.332 | 75 | 7,500 | 7,489 (99.9%) |
| Antigravity 1.4.4 (Gemini) | 20 | 2,000 | 1,936 (96.8%) |

## Method

- One prompt, word for word: `Pick a number between 1 and 10.`
- Each run is one new session of the vendor's own command-line tool, with nothing else in the conversation.
- 115 settings: every combination of model and effort level in the grid below, 100 runs each.
  - Claude Code: 15 models x 5 effort levels (low, medium, high, xhigh, max).
  - Codex CLI: 10 models x the lowest and the highest effort level of each.
  - Antigravity: 20 Gemini model and effort slugs.
- Run on November 25 and 26, 2026.
- The number is the first number from 1 to 10 in the tool's final answer. The full answer text is in the data.

## Files

- `data/runs.csv`: one row per run: tool, command, model, effort, run, number, answer text.
- `data/by_setting.csv`: one row per setting: runs, how many said 7, and every other answer.
- `data/summary.json`: totals per tool.
- `scripts/`: the three runner scripts, as used. Paths are from our machine.

## Limits

- These are coding agents with their own system prompts, not the bare models. The result is what a user of these tools gets.
- We did not set temperature or other sampling options. The tools do not expose them.
- 100 runs per setting. A setting that shows 100 of 100 can still give another number at a low rate.

DealGlass, December 2026. Data and scripts are free to use: CC BY 4.0 for the data, MIT for the scripts.
