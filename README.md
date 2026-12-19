# orca-workflow

`orca-pm` brings the [`orchestrate`](https://github.com/NuttapongPun/orchestration-workflow) workflow to [Orca](https://github.com/stablyai/orca). A Claude chat acts as your **PM** and delegates all work to supervised Orca workers. If you already use `/orchestrate`, it stays installed and still uses Claude Code subagents.

| Role | Spec | What it does |
|---|---|---|
| PM | `orca-pm/SKILL.md` | plans work, briefs and starts workers, judges results, and reports back |
| Investigator | `orca-pm/roles/investigator.md` | read-only research |
| Easy worker | `orca-pm/roles/easy-worker.md` | simple, localized changes |
| Hard worker | `orca-pm/roles/hard-worker.md` | complex changes |
| Reviewer | `orca-pm/roles/reviewer.md` | read-only review and QA, in the implementer's worktree |
| Image generator | `orca-pm/roles/image-generator.md` | image assets, made with the Codex image tool |

## Requirements

- Install Orca and put its `orca` CLI on your PATH.
- Install and sign in to the Claude, Codex, and Antigravity (`agy`) CLIs. Check that `orca agent installed` lists `claude`, `codex`, and `antigravity`.
- Use a Git repository with at least one commit.

Before your first run, set up Orca as follows.

| Setting | Value | Why |
|---|---|---|
| Orca's `orchestration` skill | Install for Claude, Codex, and Antigravity. | The PM and workers need the command guide. |
| Nested worker depth | 1 | Workers cannot start other workers. |
| Auto-close finished workers | On | The PM gets a summary and keeps access to the full report. |
| Let coordinators approve worker permission prompts | Off | Only you approve prompts. |
| Agent settings for Claude, Codex, and Antigravity | Full access for every worker | A permission prompt stops a worker until you answer. |
| Keep computer awake | On | Your phone can reach the Mac during a run. |
| Phone | Pair with the Orca mobile app. | You can supervise work away from your desk. |

To install `orchestration`, use the Install button on Orca's orchestration settings page or run `orca skills install --skill orchestration`.

## Install

1. From the repository root, link the skill into the shared skills folder.

   ```sh
   ln -s "$PWD/orca-pm" ~/.agents/skills/orca-pm
   ```

   For a fixed copy, run `cp -R orca-pm ~/.agents/skills/orca-pm` instead.

2. Link Claude's skills folder to the shared skill.

   ```sh
   ln -s ../../.agents/skills/orca-pm ~/.claude/skills/orca-pm
   ```

3. Start a fresh Claude session in Orca. Only the PM uses this skill.

## Use it

**From the desktop**

1. Open the project in the Orca desktop app.
2. Start a Claude chat in that project. Choose the model and effort in the PM row of [`orca-pm/models.md`](orca-pm/models.md).
3. Type `/orca-pm` followed by your request.
4. Answer the PM's numbered questions or reply "defaults" to accept the suggested answers.
5. When the PM says "blocked on you: approve the plan", reply "go" in the same chat.
6. Read the final report there. It starts with "ready for you" or "blocked on you".

The PM never edits files or uses Claude Code subagents. Each worker appears in its own Orca session. The PM ends its turn after starting workers and wakes when a worker reports. The workflow ends with one review, up to three fix rounds, and cleanup before the final report.

**From the phone**

Start the PM on the desktop first. Starting it from the phone is still untested.

1. Open the PM's chat in the paired Orca app.
2. Answer questions and approve the plan as you would on the desktop.
3. If the PM says a worker is waiting for permission, answer the prompt in the app.
4. Read the report in the same chat.

**If the PM stops**

- If you see "blocked on runtime binding", make sure you started the PM as a Claude chat inside Orca.
- If you hit the fallback condition in the PM row of `models.md`, start a new Claude chat with the fallback model and effort. Run `/orca-pm` again.

## Change a model

1. Open `orca-pm/models.md`. Its selection rule and figures show how each role balances cost per task, time per task, and performance. The aim is to keep each task from costing more or taking longer than it needs.
2. Edit only the role's row according to that rule. The PM reads `orca-pm/models.md` before each dispatch.
3. For the PM itself, choose the model and effort when you start the chat. The PM row only records what to pick.

## Status

In the smoke test, an `agy` worker and a Codex worker both started and reported success. The PM woke on its own. Many paths still need live tests in Orca. See [Not yet tested](AGENTS.md#not-yet-tested).

## Known limits and risks

- **Read-only roles.** The investigator and reviewer have full access. Only their instructions keep them from writing files. A prompt injection can override those instructions.
- **Web access.** The investigator may browse the web. A page can try to inject instructions.
- **Reports.** Each worker writes its report to a run directory under `$TMPDIR`, outside the project. A worker without write access there cannot send a report file.
- **Missing replies.** Antigravity in Chat mode can drop replies after background commands. Orca issue [#47103](https://github.com/stablyai/orca/issues/47103) remains open. If replies disappear, set Antigravity's Chat | CLI choice in Orca to CLI. Workers will start on the `terminal` surface.
- **Account suspension.** The investigator and the easy and hard worker fallbacks run `agy` under Orca. The `generate-image` skill gives this warning.

  > "Do not run `agy` (the Google Antigravity CLI) even if it is installed, because Google does not support other coding agents wrapping `agy` on consumer plans, and doing so can get the account suspended."

  Orca running `agy` may count as wrapping under this rule.

## Credits

This repository adapts its writing rules from the unslop and technical-writing skills in Lauren Tan's pStack ([github.com/cursor/plugins](https://github.com/cursor/plugins), MIT), and adapts its simplicity ladder from the MIT-licensed Ponytail skill ([github.com/DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)).
