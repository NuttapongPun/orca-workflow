# AGENTS.md

This repository holds `orca-pm`, a Claude Code skill that runs the orchestrate workflow on Orca workers. `README.md` is for people. This file is for agents working on the repository.

- All files are hand-written Markdown, plus one YAML file. There is no generator and no build step.
- `orca-pm/` is installed on this machine by symlink, so an edit there changes the live skill at once.
- `orca-pm/models.md` is the only file that names a model. Put no model name in `SKILL.md`, the role specs, or `README.md`.
- Every `orca` command and flag in any file must appear in `orca skills get orchestration --full` or in that command's `--help`. Check before you cite one. Do not invent flags.
- Do not start an Orca Run, Task, worktree, or worker to test an edit unless the user asks. Add anything you did not run against a live Orca to the [Not yet tested](#not-yet-tested) list in this file.
- The Codex and Antigravity role specs (investigator, image generator, easy worker, hard worker) must not name tools that only Claude Code has.

## Writing rules

Short plain words, active voice, whole sentences, sentence-case headings. ASCII only in every file. No em dashes, no en dashes, no arrows.

## Checks before a commit

Run these from the repository root. The first two must print nothing. The third must print `ok`.

```sh
grep -rniE 'fable|opus|sonnet|haiku|gpt-|gemini|hydrogen|neon|helium|terra|claude-' orca-pm README.md --exclude=models.md
perl -ne 'print "$ARGV:$.: $_" if /[^\x00-\x7F]|-\>|<\-|=\>/; close ARGV if eof' README.md AGENTS.md orca-pm/*.md orca-pm/roles/*.md
ruby -ryaml -e 'YAML.safe_load(File.read("orca-pm/SKILL.md").split(/^---$/)[1]); YAML.safe_load(File.read("orca-pm/agents/openai.yaml")); puts "ok"'
```

## Commits

Start the subject with a unicode gitmoji, the emoji character itself and not a shortcode, then a space, then a capitalised imperative sentence. Use no type or scope prefix. For example: the memo emoji, then `Add AGENTS.md with the repository rules`. The Markdown files hold the description, not the character, so they stay ASCII.

## How the skill works

The PM uses `orca orchestration` for one Run per job, one Task per task, and one `worker-start` per Task. Each worker sends a `worker_done` summary that wakes the PM. The full report stays in a file.

The PM follows the rules in `orchestrate`. It routes work by tier, gives each worker a self-contained brief, and starts workers in waves based on dependencies. It reads [`orca-pm/recovery.md`](orca-pm/recovery.md) only for failed starts, fallback retries, refused sends, failed Task replacements, or worker cancellation.

Before each dispatch, the PM reads `orca-pm/models.md` and passes `--agent`, `--model`, and `--effort` to `worker-start`. `SKILL.md`, `recovery.md`, the role specs, and `README.md` all point to that file.

## Installation and permissions

On this machine, `orchestration` uses the same links as `orca-pm`. The shared skills folder also puts `orca-pm` where Codex reads skills. Codex ignores `disable-model-invocation`, so `orca-pm/agents/openai.yaml` sets `policy.allow_implicit_invocation: false` to keep Codex workers from loading the skill on their own. The Codex and Antigravity role specs also tell workers to skip it.

The PM loads Orca's `orchestration` skill for command details. Workers follow it. Each role spec bars workers from starting other workers.

`worker-start` inherits permissions from the settings for new agent tabs. It has no flag to change them. A Claude worker in a prompting mode waits for the user at `orca orchestration send`, when writing its report, and at each test command. The Codex read-only sandbox blocks the `orca` call that sends `worker_done`.

## Runtime binding

The PM runs as a Claude chat session in Orca. It checks that `orca status --json` reports `ok: true` and `result.app.running: true`, then checks that `orca orchestration run-current --json` reports `ok: true`. A `runId` of `null` is fine. If either check fails, the PM stops with "blocked on runtime binding". The error code `no_active_sender_terminal` means the session has no Orca identity.

- On 2026-12-01, a Claude session started in the Orca app in CLI mode, a terminal tab, had no `caller` in `orca status --json`, so the skill stopped at its binding check. We have not investigated the cause.
- On 2026-12-17, a Claude chat session Orca started also had no `caller` in `orca status --json`. The skill now uses `orca orchestration run-current --json` to check for an Orca identity.

## Antigravity chat

Orca issue [#47103](https://github.com/stablyai/orca/issues/47103), "[Bug]: Antigravity Chat still drops post-background-command replies and leaves spinner stuck "Working" on agy 1.5.9 (Orca 1.4.269, after #44578)" remains open. The Antigravity worker succeeded in Chat mode in the smoke test. `worker-start` follows the Chat | CLI setting and has no `--surface` flag.

## Not yet tested

The smoke test proved an `agy` worker and a Codex worker started with `--spec-file`, each sent `worker_done` with outcome `succeeded`, and the PM woke on its own. This list records what has not run against a live Orca and is not a task list.

- The rule to give one summary per batch of workers has not run against a live Orca.
- We have not tested `--model` and `--effort` on `worker-start`, including whether Orca accepts the new model ids in `models.md` for the Reviewer, Investigator (primary and fallback), Image generator fallback, Easy worker, and Hard worker rows, and the Reviewer, Easy worker, and Hard worker fallbacks.
- We have not tested starting an Orca worker on the new Investigator, Easy worker, or Hard worker rows, or on their fallbacks. The account's access to the two new Codex models is unproven.
- We have not tested starting a live Orca worker on the new Easy worker fallback.
- We have not tested a short summary in `--body-file` paired with `--report-path` on `worker_done`.
- We have not tested recovery reads after compaction. These include `inbox` with `--terminal run:<run_id>`, `--limit`, and `--full`, and `task-list` with `--status` and `--full`. We do not know whether the full inbox read prints the report path.
- We have not tested a reviewer sharing the implementer's worktree with `--worktree current`.
- We have not tested Task dependencies with `task-create --deps`.
- We have not tested a fix round sent with `send --to dispatch:<id>` to a worker that already finished.
- We have not tested image generation by a supervised Codex worker.
- We have not tested worker sessions showing on the phone.
- We have not tested whether the image generator's model in `models.md` can call the Codex image tool.
- We have not tested a fallback retry with `worker-start --retry-of` on an attempt whose worker reported `failed`. The guide implies Orca accepts it, since a `failed` report fails the Task and `--retry-of` takes a failed Task.
- We have not tested a cross-agent fallback retry with `worker-start --retry-of` passing a different `--agent` from the failed attempt.
- We have not tested whether a usage or rate limit triggers the fallback. We also have not tested whether the PM starts every later Task for that role on its fallback for the rest of the Run.
- We have not tested a fallback retry after an `escalation` with `stopReason` `exited`.
- We have not tested the failure signal the Antigravity agent gives on a usage or rate limit, which no file records and which the Investigator fallback depends on.
- We have not tested how the PM handles dependents of a replaced failed Task. This includes creating them again with the new Task's id in `--deps`, and cancelling the old ones with `task-update --status failed --result cancelled`.
- We have not tested whether a Claude worker runs without permission prompts under the full-access setting, including writing its report under `$TMPDIR`.
- We have not tested starting a PM session from the phone.
- We have not tested the new runtime check in a Claude session started outside Orca. The live check ran in a Claude chat session inside Orca, and removing `ORCA_AGENT_SESSION_ID` simulated the outside case.
- We have not tested the new runtime check in a Claude session started in Orca's CLI mode (a terminal tab).
