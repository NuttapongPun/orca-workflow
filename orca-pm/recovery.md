# Recovery

Read this file only when one of the recovery triggers in `SKILL.md` happens. Every command below uses the Orca executable from your `orchestration` binding.

## Failed start

If a `worker-start` fails, do not rerun it. Read `failedStage` from the receipt and load the `orchestration` guide's `references/recovery-and-cleanup.md`. A retry names the failed attempt with `--retry-of <dispatch_id>` on the same Task, passes `--worktree`, `--agent`, `--model`, and `--effort` again (omitting `--effort` where `models.md` says so), because a retry does not inherit placement, and runs only after the cause changed.

## Fallback retry

Use a row's fallback from `models.md` when a start fails, a `worker_done` reports outcome `failed`, or an `escalation` arrives with `stopReason` `exited`, and the failure matches the condition the row's fallback cell names. A usage or rate limit condition shows up when the start error, report, or worker output names a usage or rate limit.

- A `worker_done` with outcome `failed` whose report gives the fallback condition gets no fix round: the same worker fails the same way again.
- An `escalation` with `stopReason` `exited` means the worker exited without `worker_done`, and Orca has failed that Dispatch. Read its output with `orca orchestration worker-read --dispatch <dispatch_id>`. If the output matches the fallback condition, run the fallback retry below; otherwise handle it under the normal `escalation` rules in `SKILL.md`.

In all three cases, start a new attempt on the same Task with `--retry-of <dispatch_id>`, passing the agent named in the fallback cell (or the row's agent when the fallback cell names none), the fallback model, and the fallback effort (omit `--effort` when effort is set by the model name):

```sh
orca orchestration worker-start --environment local --task <task_id> --retry-of <dispatch_id> --worktree <same placement> --agent <fallback agent> --model <fallback model> --effort <fallback effort>
```

The retry reuses the Task's spec, so it overwrites the report, the summary file, and the appendix files at the same paths; only the failed attempt's summary stays in the earlier `worker_done`. For a row whose fallback condition is a usage limit, after the first usage or rate limit failure for that role in a Run, start every later Task for that role on its fallback for the rest of the Run, and say so in the final report. If the row has no fallback, or the fallback attempt also fails to start, reports `failed`, or exits for that reason, stop and report **blocked on model availability**.

## Refused send

If Orca refuses `orca orchestration send --to dispatch:<dispatch_id>`, for example with `dispatch_inactive`, follow the next step the refusal names. When that step is new work, create a new Task whose brief names the earlier report and appendix paths for the worker to read (do not paste report content, apart from the few facts the task turns on), and start it with the row's agent, model, and effort from `models.md`, in the worktree the first worker wrote in: `--worktree current` when all workers share your workspace, or `--worktree path:<absolute path>` when the commander asked for separate worktrees. `--retry-of` does not fit here, because it takes only a failed Task and keeps that Task's spec.

## Replacing a failed Task and its dependents

A Task that reported `failed` stays failed, and only a Task that succeeds unblocks its dependents, so `task-list --ready` never lists a Task that names a failed one in `--deps`. When a new Task replaces a failed one, create again every Task that depends on the failed Task, directly or through another Task, with the new Task's id, and the new ids of the other Tasks you create again, in place of the old ones in `--deps`. `task-update` changes only a Task's status or note, not its dependencies. Cancel each old dependent so it settles:

```sh
orca orchestration task-update --environment local --id <task_id> --status failed --result cancelled
```

Start the new Tasks by the rule under **Start workers** in `SKILL.md`.

## Cancelling a worker

Stop a worker with `orca orchestration worker-stop --dispatch <dispatch_id>` only when the commander cancels its work, and load the `orchestration` guide's `references/recovery-and-cleanup.md` first.
