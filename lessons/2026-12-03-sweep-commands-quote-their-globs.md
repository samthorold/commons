---
address: skills/sweep
origin: samthorold/dotfiles@7126830
signal: trap
---

The Skill's example commands (the *Startup* inventory `grep -H "^address:" ~/Projects/commons/lessons/2*.md`, and the Propagation searches over `~/Projects/*/CLAUDE.md`) use unquoted globs. The Bash tool runs zsh (dotfiles, *Environment*), where a glob that matches nothing fails the whole command with "no matches found", and `~/Projects/*/CLAUDE.md` fails as soon as one project has no `CLAUDE.md`. Three agents hit it in one Sweep. Forms that work: `grep -rh "^address:" ~/Projects/commons/lessons/`, and `grep -rl --include=CLAUDE.md "guides/<guide>" ~/Projects --exclude-dir=.git --exclude-dir=commons`.
