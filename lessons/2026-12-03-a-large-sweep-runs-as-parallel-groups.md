---
address: skills/sweep
origin: samthorold/portfolio#4 (the 2026-11-02 and 2026-12-03 Sweep reports)
signal: gap
---

The Skill describes one agent working Guide by Guide, but both large Sweeps so far (50+ Lessons) ran as parallel groups of Guides, one agent each, every agent pushing straight to `main`. The Skill says nothing about that shape, so each run rebuilt it in the briefs. What it needed: one worktree per group, made from the repo itself (worktree isolation fails when the session's working directory isn't the repo, so the launcher creates the worktrees, or starts from inside the repo); one owner for each file several groups could touch (`MAP.md`, the dotfiles); the clusters held for a grill named in every brief, so no group touches them; and a merge-and-retry push loop. The Skill could give a short *Parallel run* section: when to split (inbox size), how to group (by Guide, keeping a Skill with the Guide it depends on), and those four rules.
