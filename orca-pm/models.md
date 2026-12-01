# Models

The PM reads this file before every dispatch. Each row sets the agent, model, and effort for one role. To change a model, edit its row and nothing else.

| Role | Agent | Model | Effort | Fallback |
|---|---|---|---|---|
| PM | claude | `fable` | medium | `opus`, high, when the Fable usage cap is hit |
| Reviewer | claude | `opus` | xhigh | none |
| Investigator | codex | `gpt-6.1-sol` | medium | `gpt-6.2-sol`, medium, if `gpt-6.1-sol` is no longer offered |
| Image generator | codex | `gpt-6.1-terra` | low | `gpt-6.1-sol`, low, if Terra cannot call the Codex image tool |
| Easy worker | agy | `gemini-4-hydrogen-high` | set by the model name | none |
| Hard worker | agy | `gemini-4-neon-high` | set by the model name | none |

## How a row becomes flags

Every value goes on `orca orchestration worker-start`:

- **Agent** is the `--agent` value. `claude` and `codex` are Orca agent ids as written. `agy` is the Antigravity CLI, and its Orca agent id is `antigravity`, so pass `--agent antigravity`.
- **Model** is the `--model` value, without the backticks.
- **Effort** is the `--effort` value. When the cell says "set by the model name", omit `--effort`, because the model id already carries the effort. Orca refuses `--effort` without `--model`.
- **Fallback** is used only under the condition its cell names, with the model and effort it names. The condition can show up as a start that fails, such as a model that is no longer offered, as a worker that reports `failed` with the error its cell names, such as the image generator's tool error, or as a worker that exits without reporting, which arrives as an `escalation` with `stopReason` `exited`. In each case the PM starts a new attempt on the same Task with `--retry-of` and the fallback's model and effort. "none" means the role has no fallback: if its model fails, the PM stops with "blocked on model availability". The PM stops the same way when the fallback fails for the same reason.

## Notes

- The PM row is for the user. The user picks the PM's model and effort when they start the Claude session in Orca, and switches to the fallback by starting a new session. The PM never starts itself.
- The image model is fixed at `gpt-image-2` inside Codex. No flag or setting selects another one. The Image generator row sets only the Codex text model that writes the prompt and calls the image tool.
