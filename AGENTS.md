# AGENTS.md

This repository holds `orca-pm`, a Claude Code skill that runs the orchestrate workflow on Orca workers. `README.md` is for people. This file is for agents working on the repository.

- All files are hand-written Markdown, plus one YAML file. There is no generator and no build step.
- `orca-pm/` is installed on this machine by symlink, so an edit there changes the live skill at once.
- Skill files hold only what an agent needs to run the skill. Keep reasons and decision history outside `orca-pm/`.
- `orca-pm/models.md` is the only file in the skill that names a model. Keep the reasons in `docs/model-decisions.md` and update a row's reason there when you change the row. Put no model name in `SKILL.md`, the role specs, or `README.md`.
- Every `orca` command and flag in any file must appear in `orca skills get orchestration --full` or in that command's `--help`. Check before you cite one. Do not invent flags.
- Do not start an Orca Run, Task, worktree, or worker to test an edit unless the user asks. Add anything you did not run against a live Orca to the [Not yet tested](#not-yet-tested) list in this file.
- The Codex and Antigravity role specs (investigator, image generator, easy worker, hard worker) must not name tools that only Claude Code has.

## Writing rules

Short plain words, active voice, whole sentences, sentence-case headings. ASCII only in every file. No em dashes, no en dashes, no arrows.

## Checks before a commit

Run these from the repository root. The first two must print nothing. The third must print `ok`.

```sh
grep -rniE 'fable|opus|sonnet|haiku|gpt-|gemini|hydrogen|neon|helium|terra|claude-' orca-pm README.md --exclude=models.md
perl -ne 'print "$ARGV:$.: $_" if /[^\x00-\x7F]|-\>|<\-|=\>/; close ARGV if eof' README.md AGENTS.md docs/*.md orca-pm/*.md orca-pm/roles/*.md
ruby -ryaml -e 'YAML.safe_load(File.read("orca-pm/SKILL.md").split(/^---$/)[1]); YAML.safe_load(File.read("orca-pm/agents/openai.yaml")); puts "ok"'
```

## Commits

Start the subject with a unicode gitmoji, the emoji character itself and not a shortcode, then a space, then a capitalised imperative sentence. Use no type or scope prefix. For example: the memo emoji, then `Add AGENTS.md with the repository rules`. The Markdown files hold the description, not the character, so they stay ASCII.

## How the skill works

The PM uses `orca orchestration` for one Run per job, one Task per task, and one `worker-start` per Task. Each worker sends a `worker_done` summary that wakes the PM. The full report stays in a file.

The PM follows the rules in `orchestrate`. It routes work by tier, gives each worker a self-contained brief, and starts workers in waves based on dependencies. It reads [`orca-pm/recovery.md`](orca-pm/recovery.md) only for failed starts, workers that hit a usage limit, retries on another model, refused sends, failed Task replacements, stopping a worker, or restoring its binding after compaction. It reads [`orca-pm/worktrees.md`](orca-pm/worktrees.md) only when the user asks for separate worktrees. It never reads `orca-pm/roles/`: `cat` passes each role spec to the worker.

Before each dispatch, the PM reads `orca-pm/models.md` and passes `--agent`, `--model`, and `--effort` to `worker-start`. Easy and hard workers have an ordered candidate list there, and the other roles have one row each. `SKILL.md`, `recovery.md`, the role specs, and `README.md` all point to that file.

## Installation and permissions

On this machine, `orchestration` uses the same links as `orca-pm`. The shared skills folder also puts `orca-pm` where Codex reads skills. Codex ignores `disable-model-invocation`, so `orca-pm/agents/openai.yaml` sets `policy.allow_implicit_invocation: false` to keep Codex workers from loading the skill on their own. The Codex and Antigravity role specs also tell workers to skip it.

The PM loads Orca's `orchestration` skill for command details. Workers follow it. Each role spec bars workers from starting other workers.

`worker-start` inherits permissions from the settings for new agent tabs. It has no flag to change them. A Claude worker in a prompting mode waits for the user at `orca orchestration send`, when writing its report, and at each test command. The Codex read-only sandbox blocks the `orca` call that sends `worker_done`.

## Runtime binding

The PM runs as a Claude chat session in Orca. It checks that `orca status --json` reports `ok: true` and `result.app.running: true`, then checks that `orca orchestration run-current --json` reports `ok: true`. A `runId` of `null` is fine. If either check fails, the PM stops with "blocked on runtime binding". The error code `no_active_sender_terminal` means the session has no Orca identity.

- On 2026-12-01, a Claude session started in the Orca app in CLI mode, a terminal tab, had no `caller` in `orca status --json`, so the skill stopped at its binding check. We have not investigated the cause.
- On 2026-12-17, a Claude chat session Orca started also had no `caller` in `orca status --json`. The skill now uses `orca orchestration run-current --json` to check for an Orca identity.

## Antigravity chat

Orca issue [#47103](https://github.com/stablyai/orca/issues/47103), about Antigravity Chat dropping replies after background commands, was closed as completed on 2026-12-01. The fix is in PR 53245, which also warns users on `agy` older than 1.5.15 to update. The Antigravity worker succeeded in Chat mode in the smoke test. `worker-start` follows the Chat | CLI setting and has no `--surface` flag.

## Not yet tested

The smoke test proved an `agy` worker and a Codex worker started with `--spec-file`, each sent `worker_done` with outcome `succeeded`, and the PM woke on its own. Orca's records show that on 2026-12-25 workers ran on the first Hard worker candidate and both Easy worker candidates. When Codex and Antigravity workers hit a usage limit, Orca sent an `escalation` with `failureKind` `usageLimitReached` and no `stopReason`. For two Codex workers, the PM stopped the worker and a cross-agent `worker-start --retry-of` on Antigravity completed the Task. Four Antigravity workers left alone at their limit finished after the reset. In two live runs on 2026-12-26, the PM left `roles/` unread and the Investigator fallback completed its Task. In the second run, the PM picked that fallback from the quota check without reading `recovery.md`.

This list records what has not run against a live Orca and is not a task list.

- The user reports that the earlier one-role batch rule worked for parallel investigators but failed for other workers. We have not tested the new rule for all running workers against a live Orca.
- We have not tested whether Orca accepts the model ids when starting a live worker on the second and third Hard worker candidates. The second is the first Claude model id on an Antigravity worker. `orca agent models --agent antigravity` lists that model with a medium effort.
- We have not tested recovery after compaction, including whether the PM reads `SKILL.md` again and follows **Restoring the binding** in `recovery.md`. The reads include `inbox` with `--terminal run:<run_id>`, `--limit`, and `--full`, and `task-list` with `--status` and `--full`. We do not know whether the full inbox read prints the report path. We read models with `worker-list` and `worker-show` only for finished workers, not running ones.
- We have not tested whether the PM reads `worktrees.md` when the user asks for separate worktrees.
- We have not tested image generation by a supervised Codex worker.
- We have not tested worker sessions showing on the phone.
- We have not tested whether the image generator's model in `models.md` can call the Codex image tool.
- We have not tested a retry on another model with `worker-start --retry-of` on an attempt whose worker reported `failed`. The guide implies Orca accepts it, since a `failed` report fails the Task and `--retry-of` takes a failed Task.
- We have not tested the quota check before a wave in a live Run. The command itself ran and printed the limits that were reached.
- We have not tested whether a role returns to its first model after its quota resets.
- We have not tested the candidate lists: the limit of two workers per candidate, a Task that waits for a candidate, or a Task that moves off the second or third candidate at a limit. Orca's records show that a confirmed `worker-stop` does not count toward its circuit breaker (`failure_count` stays 0). Three failed starts or exits in one `--retry-of` chain do break it.
- We have not tested a retry on another model after an `escalation` with `stopReason` `exited`.
- We have not tested how the PM handles dependents of a replaced failed Task. This includes creating them again with the new Task's id in `--deps`, and cancelling the old ones with `task-update --status failed --result cancelled`.
- We have not tested whether a Claude worker runs without permission prompts under the full-access setting, including writing its report under `$TMPDIR`.
- We have not tested starting a PM session from the phone.
- We have not tested the new runtime check in a Claude session started outside Orca. The live check ran in a Claude chat session inside Orca, and removing `ORCA_AGENT_SESSION_ID` simulated the outside case.
- We have not tested the new runtime check in a Claude session started in Orca's CLI mode (a terminal tab).
