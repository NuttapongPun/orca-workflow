# Models

The PM reads this file before every dispatch. Each row sets the agent, model, and effort for one role. To change a model, edit its row and nothing else.

| Role | Agent | Model | Effort | Fallback |
|---|---|---|---|---|
| PM | claude | `fable` | medium | `opus`, high, when the Fable usage cap is hit |
| Reviewer | claude | `fable` | medium | `opus`, high, when the Fable usage cap is hit |
| Investigator | codex | `gpt-6.1-terra` | low | claude, `sonnet`, medium, when the Codex usage limit is hit |
| Image generator | codex | `gpt-6.1-terra` | low | `gpt-6.2-sol`, low, if Terra cannot call the Codex image tool |
| Easy worker | agy | `gemini-4-neon-low` | set by the model name | claude, `sonnet`, high, when the Antigravity usage limit is hit |
| Hard worker | agy | `gemini-4-neon-medium` | set by the model name | claude, `opus`, high, when the Antigravity usage limit is hit |

## How a row becomes flags

Every value goes on `orca orchestration worker-start`:

- **Agent** is the `--agent` value. `claude` and `codex` are Orca agent ids as written. `agy` is the Antigravity CLI, and its Orca agent id is `antigravity`, so pass `--agent antigravity`.
- **Model** is the `--model` value, without the backticks.
- **Effort** is the `--effort` value. When the cell says "set by the model name", omit `--effort`, because the model id already carries the effort. That rule covers the row's own model only: a fallback cell carries its own effort, so the PM passes it as `--effort`. Orca refuses `--effort` without `--model`.
- **Fallback** applies only under the condition its cell names. A fallback cell may name an agent before the model; when it names none, the fallback uses the row's agent. A usage or rate limit condition shows up as a start that fails, a `worker_done` with outcome `failed`, or an `escalation` with `stopReason` `exited`, where the output names a usage or rate limit. Other fallback conditions, such as the image generator's tool error, show up the same way with their stated error. In each case, the PM starts a new attempt on the same Task with `worker-start --retry-of` and the fallback's agent, model, and effort (see `recovery.md`). For a row whose fallback condition is a usage limit, after the first usage or rate limit failure for that role in a Run, the PM starts every later Task for that role on the fallback for the rest of the Run, and says so in the final report. "none" means the role has no fallback: if its model fails, the PM stops with "blocked on model availability". The PM stops the same way when the fallback fails for the same reason.

## How rows are chosen

Each row balances cost per task, time per task, and performance. A task must not cost more or take longer than it needs. The numbers below come from https://artificialanalysis.ai/. Any change to a row gets a fresh look at that site and a new reason. The site's prices are API prices and do not measure how fast a subscription quota drains.

## Why each row

Numbers come from https://artificialanalysis.ai/, read on 2026-12-01. "Index" is its Intelligence Index. Cost and minutes are its per-task figures for that index.

- **PM and Reviewer**, `fable` at medium: index 56.3, $3.80, 6.7 minutes. The PM spends few tokens, so a strong model raises quality more than cost. For review, `opus` at xhigh scores 57.5 for $6.05 and 16.0 minutes: close on score, 59 percent more cost, 2.4 times the time. That is a comparison, not the fallback, which runs at high.
- **Investigator**, `gpt-6.1-terra` at low: index 29.4, $0.07, 1.3 minutes. Against `gpt-6.1-sol` at medium (46.4, $0.36, 4.7 minutes) it is 80 percent cheaper and 73 percent faster at half the token price, which protects the Codex 5-hour quota. We skipped `gpt-6.2-sol` at low (40.6, $0.18, 1.7 minutes) because its hallucination rate on the site's knowledge benchmark is 65.8 percent against 41.6 percent.
- **Investigator fallback**, `sonnet` at medium: index 30.9, $0.78, 3.8 minutes, and knowledge accuracy 45.8 percent against 45.6 percent for the primary.
- **Reviewer fallback**, `opus` at high: index 51.8, $3.46, 9.5 minutes, read on 2026-12-03. Against `opus` at xhigh it costs 43 percent less and takes 41 percent less time, for 5.7 fewer index points.
- **Easy worker**, `gemini-4-neon-low`: index 44.1, $0.88, 3.8 minutes. `gemini-4-hydrogen-high` scores 51.0 for $1.87 and 8.4 minutes.
- **Easy worker fallback**, `sonnet` at high: index 41.5, $1.64, 7.1 minutes, read on 2026-12-03. It matches the Claude Code easy worker of the sister orchestrate workflow, which also runs `sonnet` at high.
- **Hard worker**, `gemini-4-neon-medium`: index 54.9, $1.90, 8.4 minutes. High effort scores 59.8 for $3.74 and 15.5 minutes: 4.9 points for 96 percent more cost and 85 percent more time. `gemini-4-carbon` loses to it on all three at every matched effort.
- **Hard worker fallback**, `opus` at high: index 51.8, $3.46, 9.5 minutes, read on 2026-12-03. It matches the Claude Code hard worker of the sister orchestrate workflow, which also runs `opus` at high.
- **Image generator**: unchanged pick. Its fallback moved off `gpt-6.1-sol` because the site marks that model deprecated.

## Notes

- The PM row is for the user. The user picks the PM's model and effort when they start the Claude chat session in Orca, and switches to the fallback by starting a new session. The PM never starts itself.
- The image model is fixed at `gpt-image-2` inside Codex. No flag or setting selects another one. The Image generator row sets only the Codex text model that writes the prompt and calls the image tool.
