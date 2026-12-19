# orca-workflow

`orca-pm` is the [`orchestrate`](https://github.com/NuttapongPun/orchestration-workflow) workflow ported to [Orca](https://github.com/stablyai/orca). A Claude chat session that you start inside the Orca desktop app acts as the **PM**. It settles the request with you, plans, and sends every role to a supervised Orca worker through `orca orchestration`: one Run per job, one Task per task, a `worker-start` per Task, and a `worker_done` summary from each worker that wakes the PM while its full report stays in a file. It never edits files itself, and it uses no Claude Code subagents.

The rules are the same as in `orchestrate`: numbered questions with defaults up front, routing by tier, the plan gate, dependency waves, self-contained briefs, one review at the end, at most three fix rounds, a cleanup pass, and one final report that opens with either "ready for you" or "blocked on you".

| Role | Spec | What it does |
|---|---|---|
| PM | `orca-pm/SKILL.md` | plans, briefs, dispatches, judges, reports |
| Investigator | `orca-pm/roles/investigator.md` | read-only research |
| Easy worker | `orca-pm/roles/easy-worker.md` | simple, localized changes |
| Hard worker | `orca-pm/roles/hard-worker.md` | complex changes |
| Reviewer | `orca-pm/roles/reviewer.md` | read-only review and QA, in the implementer's worktree |
| Image generator | `orca-pm/roles/image-generator.md` | image assets, made with the Codex image tool |

Each role's agent, model, and effort live in [`orca-pm/models.md`](orca-pm/models.md). Each row balances cost per task, time per task, and performance so no task costs more or takes longer than it needs; `models.md` records the selection rule and the numbers behind each row. Rare error recovery paths (failed starts, fallback retries, refused sends, replacing failed Tasks, and worker cancellation) live in [`orca-pm/recovery.md`](orca-pm/recovery.md), which the PM reads only when one happens.

The old `orchestrate` skill stays installed and works as before. The two skills coexist: `/orchestrate` uses Claude Code subagents, and `/orca-pm` uses Orca workers.

## Requirements

- Orca with its `orca` CLI on your PATH, and the Claude, Codex, and Antigravity (`agy`) CLIs installed and signed in. `orca agent installed` must list `claude`, `codex`, and `antigravity`.
- A project that is a git repository with at least one commit.

Set these in Orca before the first run:

- **Orca's `orchestration` skill installed** for Claude, Codex, and Antigravity: the Install button on Orca's orchestration settings page, or `orca skills install --skill orchestration`. `orca-pm` loads it for command mechanics, and the workers follow it.
- **Nested worker depth: 1.** Workers may not start workers. Each role spec also says so.
- **Auto-close finished workers: on.** Summaries come back in `worker_done` and full reports stay in report files, so a closed worker loses nothing.
- **Let coordinators approve worker permission prompts: off.** The PM never approves prompts; you do.
- **Every worker without permission prompts.** In Orca's agent settings, set Claude, Codex, and Antigravity to full access, so no worker stops on a permission prompt. `worker-start` has no flag for this: a worker runs the way your setting for new agent tabs says. The PM never approves prompts, so a worker that hits one waits for you: a Claude worker in a prompting mode stops at the `orca orchestration send` call, at writing its report, and at each test command, and Codex's read-only sandbox blocks the `orca` call that sends `worker_done`. So the investigator and the reviewer are read-only by instruction only.
- **Keep computer awake: on**, so the phone can reach the Mac during a run.
- **Phone paired** with the Orca mobile app, for supervision away from the desk.

## Install

Link the skill directory into the shared skills folder, then link Claude's skills folder to it, the same way `orchestration` is linked on this machine:

```sh
ln -s "$PWD/orca-pm" ~/.agents/skills/orca-pm
ln -s ../../.agents/skills/orca-pm ~/.claude/skills/orca-pm
```

Run the first line from the repository root. To install a fixed copy instead of a link, use `cp -R orca-pm ~/.agents/skills/orca-pm` as the first line. Only the PM, a Claude session, uses this skill. The first line also puts it where Codex reads skills, and Codex ignores `disable-model-invocation`, so `orca-pm/agents/openai.yaml` sets `policy.allow_implicit_invocation: false` to keep Codex workers from loading it on their own. The Codex and Antigravity role specs also tell workers not to load it. Start a fresh Claude session afterwards.

## Use it

**From the desktop:**

1. Open Orca and pick the project.
2. Start a Claude chat session in that project with the model and effort in the PM row of `models.md`.
3. Type `/orca-pm` followed by your request.
4. Answer the PM's numbered questions, or reply "defaults". When it stops with "blocked on you: approve the plan", reply "go" in the same chat.
5. Workers appear as their own Orca sessions. The PM ends its turn after it starts workers and wakes when a worker reports.
6. Read the final report in the same chat.

The PM runs as a Claude chat session in Orca. It checks that `orca status --json` reports `ok: true` and `result.app.running: true`, then checks that `orca orchestration run-current --json` reports `ok: true`. A `runId` of `null` is fine. If either check fails, the PM stops with "blocked on runtime binding". The error code `no_active_sender_terminal` means the session has no Orca identity.

**From the phone:** open the paired Orca app, open the PM's chat, and use it the same way: answer questions, approve the plan, and read the report. Answer worker permission prompts there when the PM tells you a worker is waiting. Starting the PM session from the phone, as in step 2, has not been tested yet (see "Not yet tested").

If the PM hits the condition the PM row's fallback in `models.md` names, start a new Claude chat session with that fallback's model and effort and run `/orca-pm` again.

## Change a model

Edit the role's row in `orca-pm/models.md`, following its selection rule. The PM reads that file before every dispatch and passes its values on `worker-start` as `--agent`, `--model`, and `--effort`. `models.md` is the only file that names models: `SKILL.md`, `recovery.md`, the role specs, and this README point to it, so nothing else changes. The PM row only documents what you pick when you start the session.

## Not yet tested

The smoke test proved an `agy` worker and a Codex worker started with `--spec-file`, each sent `worker_done` with outcome `succeeded`, and the PM woke on its own. These parts have not run yet:

- The rule to give one summary per batch of workers has not run against a live Orca.
- `--model` and `--effort` on `worker-start`, including whether Orca accepts the new model ids in `models.md` for the Reviewer, Investigator (primary and fallback), Image generator fallback, Easy worker, and Hard worker rows, and the Reviewer, Easy worker, and Hard worker fallbacks
- starting an Orca worker on the new Investigator, Easy worker, or Hard worker rows, or on their fallbacks; the account's access to the two new Codex models is unproven
- starting a live Orca worker on the new Easy worker fallback
- a short summary in `--body-file` paired with `--report-path` on `worker_done`
- recovery reads after compaction: `inbox` with `--terminal run:<run_id>`, `--limit`, and `--full` (including whether the full inbox read prints the report path), and `task-list` with `--status` and `--full`
- a reviewer sharing the implementer's worktree with `--worktree current`
- Task dependencies with `task-create --deps`
- a fix round sent with `send --to dispatch:<id>` to a worker that already finished
- image generation by a supervised Codex worker
- worker sessions showing on the phone
- whether the image generator's model in `models.md` can call the Codex image tool
- a fallback retry with `worker-start --retry-of` on an attempt whose worker reported `failed`; the guide implies Orca accepts it, since a `failed` report fails the Task and `--retry-of` takes a failed Task
- a cross-agent fallback retry with `worker-start --retry-of` passing a different `--agent` from the failed attempt
- the usage or rate limit fallback condition, and starting every later Task for that role on its fallback for the rest of the Run
- a fallback retry after an `escalation` with `stopReason` `exited`
- the failure signal the Antigravity agent gives on a usage or rate limit, which no file records and which the Investigator fallback depends on
- dependents of a replaced failed Task: creating them again with the new Task's id in `--deps`, and cancelling the old ones with `task-update --status failed --result cancelled`
- whether a Claude worker runs without permission prompts under the full-access setting, including writing its report under `$TMPDIR`
- starting a PM session from the phone
- the new runtime check in a Claude session started outside Orca. The live check ran in a Claude chat session inside Orca, and removing `ORCA_AGENT_SESSION_ID` simulated the outside case.
- the new runtime check in a Claude session started in Orca's CLI mode (a terminal tab).

## Known limits and risks

- On 2026-12-01, a Claude session started in the Orca app in CLI mode, a terminal tab, had no `caller` in `orca status --json`, so the skill stopped at its binding check. We have not investigated the cause.
- On 2026-12-17, a Claude chat session Orca started also had no `caller` in `orca status --json`. The skill now uses `orca orchestration run-current --json` to check for an Orca identity.
- The investigator and reviewer have full access and stay read-only only because their specs say so. A prompt-injected model can ignore that.
- The investigator may browse the web, so a page it reads can try to inject instructions.
- Every worker writes its report to a run directory under `$TMPDIR`, outside the project. A worker whose agent cannot write there cannot send its report as a file.
- Orca issue [#47103](https://github.com/stablyai/orca/issues/47103), "[Bug]: Antigravity Chat still drops post-background-command replies and leaves spinner stuck "Working" on agy 1.5.9 (Orca 1.4.269, after #44578)", is open: Antigravity in Chat mode can drop replies after background commands. In the smoke test the Antigravity worker ran in Chat mode and succeeded. If replies go missing, set Antigravity's Chat | CLI choice in Orca to CLI, so its workers start on the `terminal` surface. `worker-start` has no `--surface` flag and follows that setting.
- The investigator, and the easy and hard worker fallbacks, run `agy` under Orca. The `generate-image` skill records this rule: "Do not run `agy` (the Google Antigravity CLI) even if it is installed, because Google does not support other coding agents wrapping `agy` on consumer plans, and doing so can get the account suspended." Orca driving `agy` may count as such wrapping.

## Credits

This repository adapts its writing rules from the unslop and technical-writing skills in Lauren Tan's pStack ([github.com/cursor/plugins](https://github.com/cursor/plugins), MIT), and adapts its simplicity ladder from the MIT-licensed Ponytail skill ([github.com/DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)).
