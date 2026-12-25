# Recovery

Read this file only when one of the recovery triggers in `SKILL.md` happens. Every command below uses the Orca executable from your `orchestration` binding.

## Restoring the binding

Do this after compaction, or when the Orca guide, `models.md`, or the run directory's path is no longer in your context. Restore all three before the next dispatch.

1. Run `orca skills get orchestration` again and re-read `models.md`.
2. Run `orca orchestration run-current --json` to get the Run id.
3. Read rows first, without `--full`: `orca orchestration task-list --environment local` shows every Task's id, status, and title, and `orca orchestration inbox --terminal run:<run_id> --limit 50` shows coordinator mail rows (each row previews the body in 200 characters and keeps only payload ids).
4. Find the run directory. Use `--full` only on the narrowest read that still gives the run directory's path: if a `worker_done` row appears in the inbox, run `orca orchestration inbox --terminal run:<run_id> --limit <n> --full` with the smallest `--limit` that includes one, so its `reportPath` gives `<run-dir>/reports/`; if no `worker_done` exists yet, run `orca orchestration task-list --environment local --status <status> --full` (or `--ready --full`) on the smallest non-empty group from the row listing, because each spec names a report path under `<run-dir>/reports/`. When the context was lost before the first `task-create`, no Task or message names the run directory yet, so make a new one with section 0, step 5 of `SKILL.md`.
5. To count running workers again, list them with `orca orchestration worker-list --environment local --run <run_id>`, and read each running one's model from `settings.configured.model` in `orca orchestration worker-show --environment local --dispatch <dispatch_id>`. If the field is missing, follow `followUpOf` from Dispatch to Dispatch until one has it. For an `agy` model, Orca shows the effort apart from the name.

## Failed start

If a `worker-start` fails, do not rerun it. Read `failedStage` from the receipt and load the `orchestration` guide's `references/recovery-and-cleanup.md`. A retry names the failed attempt with `--retry-of <dispatch_id>` on the same Task, passes `--worktree`, `--agent`, `--model`, and `--effort` again (omitting `--effort` where `models.md` says so), and runs only after the cause changed. Do not rely on the values Orca carries over from the failed attempt.

## Retry on another model

The Model rule and the quota check in section 4 of `SKILL.md` decide which **other model** a retry may use. After a usage limit, run the quota check first. Every model on the failed one's quota is used up too.

- **Role with one row:** the fallback when the failed attempt ran on the main model and met the fallback condition or, after a usage limit only, the main model when it ran on the fallback. If that model has no quota left, there is no other model, and the Model rule says when to stop.
- **Role with a candidate list:** after a usage limit only, the first candidate the Model rule allows. If none qualifies, the Task waits as that rule says, and you run the retry below once one does.

A fallback condition or a usage limit can show up as a start that fails, a worker that reports `failed`, or a worker that exits without reporting, when the start error, report, or worker output names it. A worker paused at its usage limit does not end the run.

Handle each failure this way:

- A `worker_done` with outcome `failed` whose report gives the fallback condition or a usage limit gets no fix round: the same worker fails the same way again.
- An `escalation` with `stopReason` `exited` means the worker exited without `worker_done`, and Orca has failed that Dispatch. Read its output with `orca orchestration worker-read --dispatch <dispatch_id>`. If the output matches the fallback condition or names a usage limit, run the retry below; otherwise handle it under the normal `escalation` rules in `SKILL.md`.
- An `escalation` with `failureKind` `usageLimitReached` and no `stopReason` means the worker paused at its usage limit, and Orca continues it by itself at `resetsAt`. If there is another model now, stop the worker as described under **Stopping a worker**, then run the retry below. If not, leave the worker and its Task alone and tell the commander the reset time.

Whether the start failed, the worker reported `failed`, the worker exited, or you stopped it at its limit, start a new attempt on the same Task with `--retry-of <dispatch_id>`, passing the other model with its agent and effort, as `models.md` gives them (omit `--effort` when effort is set by the model name):

```sh
orca orchestration worker-start --environment local --task <task_id> --retry-of <dispatch_id> --worktree <same placement> --agent <its agent> --model <other model> --effort <its effort>
```

The retry reuses the Task's spec, so it overwrites the report, the summary file, and the appendix files at the same paths; only the failed attempt's summary stays in the earlier `worker_done`. For a role that writes files, as soon as the retry starts, use `orca orchestration send --to dispatch:<new dispatch_id> --subject "<topic>" --body-file <file>` to tell it that the earlier worker may have left partial edits in the worktree, and that it must check them and build on them. When the failed attempt was a follow-up, such as a fix round, its Task's spec holds only your follow-up message, so for any role send a message that also gives the paths of the original Task's spec file and report to read first.

## Refused send

If Orca refuses `orca orchestration send --to dispatch:<dispatch_id>`, for example with `dispatch_inactive`, follow the next step the refusal names. When that step is new work, create a new Task whose brief names the earlier report and appendix paths for the worker to read (do not paste report content, apart from the few facts the task turns on), and start it with an agent, model, and effort under the Model rule, in the worktree the first worker wrote in: `--worktree current` when all workers share your workspace, or `--worktree path:<absolute path>` when the commander asked for separate worktrees. `--retry-of` does not fit here, because it takes only a failed Task and keeps that Task's spec.

## Replacing a failed Task and its dependents

A Task that reported `failed` stays failed, and only a Task that succeeds unblocks its dependents, so `task-list --ready` never lists a Task that names a failed one in `--deps`. When a new Task replaces a failed one, create again every Task that depends on the failed Task, directly or through another Task, with the new Task's id, and the new ids of the other Tasks you create again, in place of the old ones in `--deps`. `task-update` changes only a Task's status or note, not its dependencies. Cancel each old dependent so it settles:

```sh
orca orchestration task-update --environment local --id <task_id> --status failed --result cancelled
```

Start the new Tasks by the rule under **Start workers** in `SKILL.md`.

## Stopping a worker

Stop a worker with `orca orchestration worker-stop --dispatch <dispatch_id>` only when the commander cancels its work or a usage limit moves its Task to another model. Load the `orchestration` guide's `references/recovery-and-cleanup.md` first. Do not retry the Task until the receipt or `worker-show` confirms the stop, or two workers could edit the same files.
