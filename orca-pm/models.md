# Models

The PM reads this file before every dispatch. Each row sets the agent, model, and effort for one role. To change a model, edit its row and nothing else.

| Role | Agent | Model | Effort | Fallback |
|---|---|---|---|---|
| PM | claude | `opus` | medium | `sonnet`, high, when the Opus usage cap is hit |
| Reviewer | claude | `opus` | medium | `sonnet`, high, when the Opus usage cap is hit |
| Investigator | agy | `gemini-4-hydrogen-medium` | set by the model name | claude, `sonnet`, medium, when the Antigravity usage limit is hit |
| Image generator | codex | `gpt-6.1-terra` | low | `gpt-6.2-sol`, low, if Terra cannot call the Codex image tool |
| Easy worker | codex | `gpt-6.2-sol` | low | agy, `gemini-helium-medium`, when the Codex usage limit is hit |
| Hard worker | codex | `gpt-6.3-astra` | medium | agy, `gemini-4-neon-medium`, when the Codex usage limit is hit |

## How a row becomes flags

Every value goes on `orca orchestration worker-start`:

- **Agent** is the `--agent` value. `claude` and `codex` are Orca agent ids as written. `agy` is the Antigravity CLI, and its Orca agent id is `antigravity`, so pass `--agent antigravity`.
- **Model** is the `--model` value, without the backticks.
- **Effort** is the `--effort` value. When the cell says "set by the model name", omit `--effort`, because the model id already carries the effort. The same holds for a fallback on `agy`, which omits `--effort`; a fallback cell that gives an effort passes it as `--effort`. Orca refuses `--effort` without `--model`.
- **Fallback** applies only under the condition its cell names. A fallback cell may name an agent before the model; when it names none, the fallback uses the row's agent. A usage or rate limit condition shows up as a start that fails, a `worker_done` with outcome `failed`, or an `escalation` with `stopReason` `exited`, where the output names a usage or rate limit. Other fallback conditions, such as the image generator's tool error, show up the same way with their stated error. In each case, the PM starts a new attempt on the same Task with `worker-start --retry-of` and the fallback's agent, model, and effort (see `recovery.md`). For a row whose fallback condition is a usage limit, after the first usage or rate limit failure for that role in a Run, the PM starts every later Task for that role on the fallback for the rest of the Run, and says so in the final report. "none" means the role has no fallback: if its model fails, the PM stops with "blocked on model availability". The PM stops the same way when the fallback fails for the same reason.

## How rows are chosen

Each row balances cost per task, time per task, and performance. A task must not cost more or take longer than it needs. The numbers below come from https://artificialanalysis.ai/. Any change to a row gets a fresh look at that site and a new reason. The site's prices are API prices and do not measure how fast a subscription quota drains.

## Why each row

Numbers come from https://artificialanalysis.ai/. "Index" is its Intelligence Index, "TB" is Terminal-Bench 4.1, and "FC" is FrontierCode 2.0. Cost and minutes are its per-task figures. Each bullet names the date its numbers were read. The bullets dated 2026-12-19 and 2026-12-22 use Intelligence Index v5.1 figures, and the older bullets use v5.0.

- **PM and Reviewer**, `opus` at medium: index 58.9, TB 66.2 percent, FC 52.9 percent, $1.62, 4.6 minutes, read on 2026-12-22. Against `fable` at medium (index 53.5, TB 54.5 percent, FC 41.3 percent, $4.61, 8.6 minutes, read on 2026-12-22), it beats every score, costs 65 percent less, and takes 47 percent less time.
- **Investigator**, `gemini-4-hydrogen-medium`: index 41.1, TB 28.3 percent, FC 31.5 percent, $0.80, 3.4 minutes, hallucination 12.5 percent, read on 2026-12-14. It moves the most frequent role off the Codex 5-hour quota, and its hallucination rate is 12.5 percent against 39.6 percent for `gpt-6.1-terra` at medium and 41.6 percent at low, which matters most for research. It scores close to `gpt-6.1-terra` at medium on coding (TB 28.3 against 31.8 percent, FC 31.5 against 34.5 percent, at $0.17 and 2.9 minutes) at about 4.7 times the cost per task.
- **Investigator fallback**, `sonnet` at medium: index 49.1, TB 52.0 percent, FC 48.2 percent, $0.74, 3.4 minutes, read on 2026-12-22. It handles research on Claude when the Antigravity usage limit is hit.
- **PM and Reviewer fallback**, `sonnet` at high: index 54.2, TB 57.1 percent, FC 52.4 percent, $1.42, 5.9 minutes, read on 2026-12-22. The fallback must use a different model from the primary. It beats `fable` at medium on every score and costs 69 percent less.
- **Easy worker**, `gpt-6.2-sol` at low: index 35.9, TB 37.9 percent, FC 31.4 percent, $0.22, 2.4 minutes, read on 2026-12-19. The fallback, `gemini-helium-medium`, scores 1.5 percentage points higher on TB and 7.6 points lower on FC. The primary costs 76 percent less and takes 17 percent less time.
- **Easy worker fallback**, `gemini-helium-medium`: index 39.9, TB 39.4 percent, FC 23.8 percent, $0.91, 2.9 minutes, read on 2026-12-19. Against `gemini-4-neon-low` (TB 32.8 percent, FC 26.9 percent, $1.02, 3.5 minutes), it scores 6.6 percentage points higher on TB and 3.1 points lower on FC, costs 11 percent less, and takes 17 percent less time. A Codex limit moves easy work to Antigravity and leaves the Claude quota for the PM and the reviewer.
- **Hard worker**, `gpt-6.3-astra` at medium: index 57.2, TB 60.6 percent, FC 44.8 percent, $1.01, 2.2 minutes, read on 2026-12-14. Against `gemini-4-neon-medium` (index 54.9, TB 55.1 percent, FC 36.9 percent, $1.90, 6.4 minutes), it beats every score, costs 47 percent less, and takes 65 percent less time. Its token price is four times that of `gpt-6.2-sol` ($8 and $40 per million tokens against $2 and $10), so it drains the Codex quota faster.
- **Hard worker fallback**, `gemini-4-neon-medium`: index 54.9, TB 55.1 percent, FC 36.9 percent, $1.90, 6.4 minutes, read on 2026-12-14. A Codex limit moves hard work to Antigravity and leaves the Claude quota for the PM and the reviewer.
- **Image generator**: unchanged pick. Its fallback moved off `gpt-6.1-sol` because the site marks that model deprecated.

## Notes

- The PM row is for the user. The user picks the PM's model and effort when they start the Claude chat session in Orca, and switches to the fallback by starting a new session. The PM never starts itself.
- The image model is fixed at `gpt-image-2` inside Codex. No flag or setting selects another one. The Image generator row sets only the Codex text model that writes the prompt and calls the image tool.
