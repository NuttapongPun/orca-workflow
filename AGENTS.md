# AGENTS.md

This repository holds `orca-pm`, a Claude Code skill that runs the orchestrate workflow on Orca workers. `README.md` is for people. This file is for agents working on the repository.

- All files are hand-written Markdown, plus one YAML file. There is no generator and no build step.
- `orca-pm/` is installed on this machine by symlink, so an edit there changes the live skill at once.
- `orca-pm/models.md` is the only file that names a model. Put no model name in `SKILL.md`, the role specs, or `README.md`.
- Every `orca` command and flag in any file must appear in `orca skills get orchestration --full` or in that command's `--help`. Check before you cite one. Do not invent flags.
- Do not start an Orca Run, Task, worktree, or worker to test an edit unless the user asks. Add anything you did not run against a live Orca to the "Not yet tested" list in `README.md`.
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
