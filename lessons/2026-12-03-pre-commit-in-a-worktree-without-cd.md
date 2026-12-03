---
address: dotfiles claude/CLAUDE.md#permissions--allowlists-claude-code
origin: samthorold/go-slow#387
signal: trap
---

The standalone-commands rule says to use `git -C <path>` instead of `cd`, but `pre-commit` has no `-C` option and fails when run outside a git working tree, so an agent working a worktree by absolute path can't run the repo's checks. What worked: `env GIT_DIR=<repo>/.git/worktrees/<name> GIT_WORK_TREE=<worktree> pre-commit run --all-files` (or the Stack's `uv run --locked pre-commit …` with the same variables). The trap could name it beside `git -C`, or a wrapper script taking the worktree path could run any tool from inside it.
