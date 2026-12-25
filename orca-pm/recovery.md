# Recovery

Read this file only when one of the recovery triggers in `SKILL.md` happens. Every command below uses the Orca executable from your `orchestration` binding.

## Failed start

If a `worker-start` fails, do not rerun it. Read `failedStage` from the receipt and load the `orchestration` guide's `references/recovery-and-cleanup.md`. A retry names the failed attempt with `--retry-of <dispatch_id>` on the same Task, passes `--worktree`, `--agent`, `--model`, and `--effort` again (omitting `--effort` where `models.md` says so), because a retry does not inherit placement, and runs only after the cause changed.

## Retry on another model

The Model rule and the quota check in section 4 of `SKILL.md` decide which **other model** a retry may use. After a usage limit, run the quota check first. Every model on the failed one's quota is used up too.

- **Role with one row:** the fallback when the failed attempt ran on the main model and met the fallback condition or, after a usage limit only, the main model when it ran on the fallback. If that model has no quota left, there is no other model, and the Model rule says when to stop.
- **Role with a candidate list:** after a usage limit only, the first candidate the Model rule allows. If none qualifies, the Task waits as that rule says, and you run the retry below once one does.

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
