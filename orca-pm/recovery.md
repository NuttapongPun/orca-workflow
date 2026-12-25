# Recovery

Read this file only when one of the recovery triggers in `SKILL.md` happens. Every command below uses the Orca executable from your `orchestration` binding.

## Failed start

If a `worker-start` fails, do not rerun it. Read `failedStage` from the receipt and load the `orchestration` guide's `references/recovery-and-cleanup.md`. A retry names the failed attempt with `--retry-of <dispatch_id>` on the same Task, passes `--worktree`, `--agent`, `--model`, and `--effort` again (omitting `--effort` where `models.md` says so), because a retry does not inherit placement, and runs only after the cause changed.

## Fallback retry

Follow the Model rule in section 4 of `SKILL.md` to decide whether to retry or to stop, as for a role with no fallback. A retry uses the row's **other model**: the fallback when the failed attempt ran on the main model or, after a usage limit only, the main model when it ran on the fallback. After a usage limit, retry only when the quota check in that section does not list the other model's quota. A model on the same quota as the failed one has no quota left.

- A `worker_done` with outcome `failed` whose report gives the fallback condition or a usage limit gets no fix round: the same worker fails the same way again.
- An `escalation` with `stopReason` `exited` means the worker exited without `worker_done`, and Orca has failed that Dispatch. Read its output with `orca orchestration worker-read --dispatch <dispatch_id>`. If the output matches the fallback condition or names a usage limit, run the retry below; otherwise handle it under the normal `escalation` rules in `SKILL.md`.
- An `escalation` with `failureKind` `usageLimitReached` and no `stopReason` means the worker paused at its usage limit, and Orca continues it by itself at `resetsAt`. Run the quota check. If the other model has quota left, stop the worker as described under **Stopping a worker**, then run the retry below. If not, leave the worker and its Task alone and tell the commander the reset time.

Whether the start failed, the worker reported `failed`, the worker exited, or you stopped it at its limit, start a new attempt on the same Task with `--retry-of <dispatch_id>`, passing the other model with its agent and effort, as `models.md` gives them (omit `--effort` when effort is set by the model name):

```sh
orca orchestration worker-start --environment local --task <task_id> --retry-of <dispatch_id> --worktree <same placement> --agent <its agent> --model <other model> --effort <its effort>
```

The retry reuses the Task's spec, so it overwrites the report, the summary file, and the appendix files at the same paths; only the failed attempt's summary stays in the earlier `worker_done`. For a role that writes files, as soon as the retry starts, use `orca orchestration send --to dispatch:<new dispatch_id> --subject "<topic>" --body-file <file>` to tell it that the earlier worker may have left partial edits in the worktree, and that it must check them and build on them.

## Refused send

If Orca refuses `orca orchestration send --to dispatch:<dispatch_id>`, for example with `dispatch_inactive`, follow the next step the refusal names. When that step is new work, create a new Task whose brief names the earlier report and appendix paths for the worker to read (do not paste report content, apart from the few facts the task turns on), and start it with the row's agent, model, and effort from `models.md`, in the worktree the first worker wrote in: `--worktree current` when all workers share your workspace, or `--worktree path:<absolute path>` when the commander asked for separate worktrees. `--retry-of` does not fit here, because it takes only a failed Task and keeps that Task's spec.

## Replacing a failed Task and its dependents

A Task that reported `failed` stays failed, and only a Task that succeeds unblocks its dependents, so `task-list --ready` never lists a Task that names a failed one in `--deps`. When a new Task replaces a failed one, create again every Task that depends on the failed Task, directly or through another Task, with the new Task's id, and the new ids of the other Tasks you create again, in place of the old ones in `--deps`. `task-update` changes only a Task's status or note, not its dependencies. Cancel each old dependent so it settles:

```sh
orca orchestration task-update --environment local --id <task_id> --status failed --result cancelled
```

Start the new Tasks by the rule under **Start workers** in `SKILL.md`.

## Stopping a worker

Stop a worker with `orca orchestration worker-stop --dispatch <dispatch_id>` only when the commander cancels its work or a usage limit moves its Task to another model. Load the `orchestration` guide's `references/recovery-and-cleanup.md` first. Do not retry the Task until the receipt or `worker-show` confirms the stop, or two workers could edit the same files.
