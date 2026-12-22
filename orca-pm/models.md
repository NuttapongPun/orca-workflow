# Models

The PM reads this file before every dispatch. Each row sets the agent, model, and effort for one role.

| Role | Agent | Model | Effort | Fallback |
|---|---|---|---|---|
| PM | claude | `opus` | medium | `sonnet`, high, when the Opus usage cap is hit |
| Reviewer | claude | `opus` | medium | `sonnet`, high, when the Opus usage cap is hit |
| Investigator | agy | `gemini-4-hydrogen-medium` | set by the model name | claude, `sonnet`, medium, when the Antigravity usage limit is hit |
| Image generator | codex | `gpt-6.1-terra` | low | `gpt-6.2-sol`, low, if Terra cannot call the Codex image tool |
| Easy worker | codex | `gpt-6.2-sol` | low | agy, `gemini-helium-medium`, when the Codex usage limit is hit |
| Hard worker | codex | `gpt-6.3-astra` | medium | agy, `gemini-4-neon-medium`, when the Codex usage limit is hit |

## How a row becomes flags

Every value goes on `orca orchestration worker-start`:

- **Agent** is the `--agent` value. `claude` and `codex` are Orca agent ids as written. `agy` is the Antigravity CLI, and its Orca agent id is `antigravity`, so pass `--agent antigravity`.
- **Model** is the `--model` value, without the backticks.
- **Effort** is the `--effort` value. When the cell says "set by the model name", omit `--effort`, because the model id already carries the effort. The same holds for a fallback on `agy`, which omits `--effort`; a fallback cell that gives an effort passes it as `--effort`. Orca refuses `--effort` without `--model`.
- **Fallback** may name an agent before the model. If it names none, use the row's agent. The Model rule in section 4 of `SKILL.md` says when to use it, and `recovery.md` says how to retry.

The PM row is for the user, who picks the model and effort when starting the Claude chat session in Orca and starts a new session to switch to the fallback. The PM never starts itself.
