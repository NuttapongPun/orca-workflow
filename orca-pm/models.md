# Models

The PM reads this file before every dispatch. Each row sets an agent, a model, and an effort. The Model rule in section 4 of `SKILL.md` says how to pick one.

## Roles with one row

| Role | Agent | Model | Effort | Fallback |
|---|---|---|---|---|
| PM | claude | `opus` | medium | none |
| Reviewer | claude | `opus` | medium | none |
| Investigator | agy | `gemini-4-hydrogen-medium` | set by the model name | claude, `sonnet`, medium, when the `Gemini Models` usage limit on agy is hit |
| Image generator | codex | `gpt-6.1-terra` | low | `gpt-6.2-sol`, low, if Terra cannot call the Codex image tool |

## Roles with a candidate list

Each row is one candidate. The PM goes through a role's rows from top to bottom.

| Role | Agent | Model | Effort |
|---|---|---|---|
| Hard worker | codex | `gpt-6.3-astra` | medium |
| Hard worker | agy | `claude-opus-5-5-medium` | set by the model name |
| Hard worker | claude | `sonnet` | medium |
| Easy worker | codex | `gpt-6.2-sol` | low |
| Easy worker | agy | `gemini-helium-medium` | set by the model name |

## How a row becomes flags

Every value goes on `orca orchestration worker-start`:

- **Agent** is the `--agent` value. `claude` and `codex` are Orca agent ids as written. `agy` is the Antigravity CLI, and its Orca agent id is `antigravity`, so pass `--agent antigravity`.
- **Model** is the `--model` value, without the backticks.
- **Effort** is the `--effort` value. When the cell says "set by the model name", omit `--effort`, because the model id already carries the effort. A fallback cell that gives an effort passes it as `--effort`. Orca refuses `--effort` without `--model`.
- **Fallback** may name an agent before the model. If it names none, use the row's agent.

The PM row is for the user, who picks the model and effort when starting the Claude chat session in Orca. The PM never starts itself.

## Which quota a model uses

These are the names the quota check in section 4 of `SKILL.md` prints. Each quota has its own 5-hour and weekly limit.

- Every model on the `claude` agent uses `claude`, and every model on `codex` uses `codex`.
- On `agy`, a `gemini-` model uses `Gemini Models`, and a `claude-` model uses `Claude and GPT models`.
