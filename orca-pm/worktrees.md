# Separate worktrees

Read this file only when the commander asks for separate worktrees.

Start writers with `--worktree new-child --name <short-name>`; their changes then stay in those worktrees, and merging them is a step for the commander.

Separate worktrees do not share uncommitted files: a later wave cannot see what an earlier wave wrote in another worktree, and one reviewer cannot see several worktrees. Tell the commander this in the plan, and either start dependents and the reviewer with `--worktree path:<absolute path>` on the implementer's worktree, or run one review per worktree.
