---
address: guides/agentic-development/agents-in-parallel.md
origin: samthorold/explorers#931
signal: contradiction
---

The cleanup Convention says `git branch -d` refusing a squash-merged branch "means checking that its PR merged, not forcing it". It doesn't say what to do once the check passes. `-d` will refuse such a branch for ever, since a squash merge never makes its commits ancestors of `main`, so read literally the branch is never deleted, which is the leftover the Convention exists to prevent. An agent cleaning up after a merged PR used `git branch -D`, the only way to delete it. The Convention could say: once `gh pr view <n> --json state` shows MERGED (or the squash commit is on `main`), delete it with `-D`. The dotfiles allowlist note (`Bash(git branch -d*)`) would then need `-D` too, or a wrapper that checks the PR first.
