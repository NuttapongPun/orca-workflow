# Model decisions

This file records why each row in [models.md](../orca-pm/models.md) was picked. The PM does not read it, and whoever changes a row updates its reason here.

## How rows are chosen

Each row balances cost per task, time per task, and performance. A task must not cost more or take longer than it needs. The numbers below come from https://artificialanalysis.ai/. Any change to a row gets a fresh look at that site and a new reason. The site's prices are API prices and do not measure how fast a subscription quota drains.

## Why each row

Numbers come from https://artificialanalysis.ai/. "Index" is its Intelligence Index, "TB" is Terminal-Bench 4.1, and "FC" is FrontierCode-AA 2.0. Cost and minutes are its per-task figures. Numbers were read on 2026-12-26 with Intelligence Index v5.1.1 unless a bullet names another date. Numbers dated 2026-12-19 and 2026-12-22 use v5.1, and older ones use v5.0.

- **PM and Reviewer**, `opus` at medium: index 58.9, TB 66.2 percent, FC 52.9 percent, $1.62, 4.7 minutes. Against `fable` at medium (index 53.6, TB 55.6 percent, no FC score, $4.57, 8.7 minutes), it scores higher on index and TB, costs 65 percent less, and takes 46 percent less time. These rows have no fallback, because all models on the `claude` agent share one quota and a Claude fallback would not help.
- **Investigator**, `gemini-4-hydrogen-medium`: index 36.4, TB 28.8 percent, FC 31.5 percent, $0.95, 3.9 minutes, hallucination 12.5 percent. It keeps the most frequent role off the Codex 5-hour quota. Its hallucination rate, which matters most for research, compares with 39.6 percent for `gpt-6.1-terra` at medium and 41.6 percent at low (read on 2026-12-14). It scores close to `gpt-6.1-terra` at medium on coding (TB 28.8 against 31.8 percent, FC 31.5 against 34.5 percent, with the `gpt-6.1-terra` scores read on 2026-12-14) at 4.75 times the cost per task ($0.95 against $0.20, with 3.6 minutes for `gpt-6.1-terra`). Google released `gemini-helium` on 2026-12-18 as Hydrogen's successor. Hydrogen is not deprecated, and it stays because `gemini-helium-medium` hallucinates more, at 19.9 percent.
- **Investigator fallback**, `sonnet` at medium: index 49.1, TB 52.0 percent, FC 48.2 percent, $0.74, 3.4 minutes, read on 2026-12-22. It handles research on Claude when the `Gemini Models` limit on agy is hit.
- **Easy worker, first**, `gpt-6.2-sol` at low: index 35.9, TB 37.9 percent, FC 31.4 percent, $0.22, 2.1 minutes. The second candidate, `gemini-helium-medium`, scores 1.5 percentage points higher on TB and 7.6 points lower on FC. The first costs 76 percent less and takes 38 percent less time.
- **Easy worker, second**, `gemini-helium-medium`: index 39.9, TB 39.4 percent, FC 23.8 percent, $0.91, 3.4 minutes. Against `gemini-4-neon-low` (TB 32.8 percent and FC 26.9 percent, read on 2026-12-19, $1.02, 3.5 minutes), it scores 6.6 percentage points higher on TB and 3.1 points lower on FC, costs 11 percent less, and takes 3 percent less time. Easy work has no Claude candidate, which leaves that quota for the PM, the reviewer, and hard work.
- **Hard worker, first**, `gpt-6.3-astra` at medium: index 53.7, TB 60.6 percent, FC 44.8 percent, $1.20, 3.3 minutes. It beats `gemini-4-neon-medium` and `claude-opus-5-5-medium` on every score. It costs 45 percent less than the first and 59 percent less than the second, and takes 57 percent less time than either. Its token price is four times that of `gpt-6.2-sol` ($8 and $40 per million tokens against $2 and $10), so it drains the Codex quota faster.
- **Hard worker, second**, `claude-opus-5-5-medium` on agy: index 44.7, TB 53.0 percent, FC 33.1 percent, $2.91, 7.7 minutes. It is not better than the earlier fallback, `gemini-4-neon-medium` (index 50.5, TB 55.1 percent, FC 36.9 percent, $2.18, 7.7 minutes): it scores lower on all three, costs 33 percent more, and takes the same time. It was picked for its quota. It uses the `Claude and GPT models` group on agy, which was unused, and leaves the `Gemini Models` group to the investigator and the easy worker. That group is also separate from the `claude` agent's quota, which the PM and the reviewer use. At high effort it scores 3.1 points higher on TB and 2.8 higher on FC, but costs 43 percent more and takes 38 percent more time.
- **Hard worker, third**, `sonnet` at medium: the Investigator fallback bullet has its index scores.
- **Hard worker on the Coding Agent Index v2.1**, each model in its vendor's CLI: `gpt-6.3-astra` at medium scores 50.0 at $1.05 and 8.1 minutes, Opus 5.5 at medium scores 46.8 at $1.88 and 17.4 minutes, and Sonnet 5.6 at medium scores 50.2 at $0.66 and 15.4 minutes. The site measured Opus 5.5 in Claude Code, not agy.
- **Image generator**: unchanged pick. Its fallback moved off `gpt-6.1-sol` because the site marks that model deprecated.

## Why the quota rules

The 5-hour limits ran out during bursts while weekly quota went unused. Measured on this machine, one Codex week holds about 6.5 full 5-hour windows, and one agy `Gemini Models` week holds about 3.8.

- **Quota check before each wave.** The earlier rule kept a role on its fallback for the rest of the Run. On 2026-12-25 the Codex quota reset at 21:21, but the next new hard worker started there at 23:20. Orca does not refresh the numbers on each call, so the PM still acts on a worker that fails on a limit.
- **Candidate lists.** Easy and hard work runs in parallel, so spreading it over several quotas keeps one 5-hour limit from stopping it and uses more of each week. Codex comes first for its score and speed on hard work, and for its cost and speed on easy work. Antigravity comes second because its quotas are separate. The Claude plan comes last because the PM and the reviewer depend on it.
- **Two workers per candidate.** On 2026-12-25 four Codex workers started together. With two more Codex workers and one follow-up that started later, they used a 5-hour window in about 35 minutes. The agy `Gemini Models` group also hit its limit that evening. A limit of two slows the drain. A limit of one would send the second hard Task to a weaker model while Codex still had quota. The limit counts per candidate, so a mixed wave can run four workers on the Codex quota, two hard and two easy. The easy model should use far less of it, because its token price is a quarter of the hard model's.

## Considered and left out

OpenCode's free DeepSeek V4.1 Flash was considered for easy work. At high effort it scores 46.5 on the Coding Agent Index v2.1 at $0.36 and 16.8 minutes, read on 2026-12-26 and measured in the DSH harness, not OpenCode. It is left out for now for three reasons:

- An OpenCode worker can start on a different or paid model. Orca issue [#54273](https://github.com/stablyai/orca/issues/54273) is open.
- Orca can report a working OpenCode worker as stopped, as in issue [#78936](https://github.com/stablyai/orca/issues/78936). The fix, PR 82633, merged on 2026-12-25 and is not in the installed Orca 1.4.322.
- Orca reports no quota for the free models, so the quota check cannot see their limits.

## Image model

The image model is fixed at `gpt-image-2` inside Codex. No flag or setting selects another one. The Image generator row sets only the Codex text model that writes the prompt and calls the image tool.
