---
name: sweep
description: Run the recurring Sweep of the Commons: promote, reject or drop the Lessons in the inbox one Guide at a time, review Known traps against their *remove when*, check that each Adopter's Imported Guides apply to it, and record the Propagation each Revision needs. Use when user says "sweep", "run the sweep", "process lessons", "clear the inbox", or wants the Commons brought up to date with what Adopters have learned.
---

# Sweep

The recurring review the vocabulary calls a **Sweep** (`~/.claude/commons/CONTEXT.md`), run when the owner chooses. How a Lesson is judged and what each outcome leaves behind is `~/.claude/commons/lessons/README.md` (*Promotion*); this Skill applies it. Where they seem to disagree, the README wins.

The owner is present, so give every verdict as a recommendation the run acts on unless corrected (Agentic development Guide, *decide, record, carry on*), and batch the verdicts per Guide rather than asking Lesson by Lesson.

## Arguments

- none: the whole inbox, then Known traps and Imports, each if its last pass is more than a month old.
- a Guide (`model-calls`, `web-apps`, …): only that Guide's Lessons.
- `traps`: only the Known traps pass.
- `imports`: only the Imports pass.

## Startup

1. **Read the findings since the last Sweep.** The recurring sweep's issue is named in the Portfolio (`~/Projects/portfolio/projects.md`). Read its comments back to the last full Sweep: idle sweeps have already judged some Lessons and traps, so start from their verdicts instead of judging again.
2. **Inventory the inbox**, grouped by Address with each Lesson's age:

   ```
   grep -r --exclude=README.md "^address:" ~/Projects/commons/lessons/
   ```

   Commands here search directories rather than globs: the Bash tool runs zsh, where a glob that matches nothing fails the whole command (dotfiles `CLAUDE.md`, *Every Bash call*).

   A Lesson addressed to a detail file (`guides/<guide>/<file>.md`) is in its Guide's group. Skip Lessons with a `waiting:` line whose condition still isn't met, and list them separately. A Lesson whose text sets its own condition ("promote once…") without a `waiting:` line is waiting too: add the line.
3. **Present the plan**: the Guides in order of how many Lessons each has, most first. Flag a Guide with **three or more Lessons on one Stance**, or Lessons that contradict the Guide rather than add to it: that is a Guide still taking shape, and promoting one Lesson at a time would patch it over and over. Many Lessons on separate items are not a cluster; promote them. For a flagged Guide, recommend a `needs-design` issue for a grill (on the Portfolio repo, since it spans Adopters), with the Lessons listed, instead of promoting them here. A Lesson that arrives for a Guide already waiting on a grill is added to that issue. The owner may take the grill there and then. For a large inbox, include the groups it splits into (*Parallel run*).
4. **Track the plan**: one task per Guide in it, a separate `TaskCreate` call each, marked `in_progress` and `completed` as the run goes, so the owner can see where a long run is.

## Per Guide

Work through one Guide at a time, and finish each (committed and pushed) before starting the next, so a run stopped halfway leaves nothing half-promoted. Lessons addressed to a Skill go through the same steps, one commit per Skill.

1. **Read side by side**: the Guide and its detail files (`guides/<guide>/`), every Lesson addressed to it, and each Lesson's Origin (the commit or PR, via `gh` or the local clone). Then do the README's *on touch* search of the Adopters' docs for Local knowledge about the same Guide that was never recorded as a Lesson.
2. **Decide each Lesson** with the README's table, plus one more outcome:
   - **Promoted**, **Rejected but worth knowing**, **Local or trivial**, **Split**: as the README says, which also says whether a Promotion lands in the condensed Guide or a detail file.
   - **Already answered in a detail file**: the condensing failed, not the Guide (the README's *Promotion*; `CONTEXT.md`, *Channels*). Fix the when-line that should have sent the agent to that file; if no when-line could name the moment, move the detail back into the condensed part. Then delete the Lesson.
   - **Waiting**: true as far as it goes, but its evidence is one Adopter and the Promotion depends on a second, or on a reading not yet taken. Add a `waiting: <condition>` line to its frontmatter. A Lesson that is still waiting **30 days** after it was written is decided at this Sweep, one way or the other: an inbox that keeps Lessons forever has become a reference. A Lesson held for a grill (`waiting: the grill on … (portfolio#N)`) is not decided alone, which would pre-empt the grill; instead, once its grill issue is 30 days old, raise that issue with the owner at each Sweep, to be scheduled or closed (closing it sends its Lessons back to be decided one by one).
   - Check the Address too: a Lesson may belong to a broader or narrower Guide than the one it names (*one home per rule*), or to a Guide that doesn't exist yet. A missing Guide goes on `MAP.md`'s Known Gaps. It may also belong outside the Commons: a fix to the machine's setup (a tool's config, a VM's size) or to the agent harness goes in the dotfiles, and a committed config there outranks any Guide line.
3. **Present the verdicts** for this Guide in one table (Lesson, outcome, the text that will land, in a line), then apply them.
4. **Write the Revision.** Check it against `CONTEXT.md` before committing: a Stance has all four parts, a Known trap has its *remove when*, nothing restates another Guide, and a trap sits as high on the ladder as it can. A Promotion into a detail file is reached by its when-line (README, *Promotion*). Then grep the Skills for copies of each rule the Revision changes (README, *On touch*). **The Commons is public**: generic wording, no private project names (they're in the Portfolio), Origins only in the Lesson files being deleted, not in Guide text.
5. **Commit** the Guide change and the deleted Lesson files together, straight to `main`, with each Lesson's outcome and reason in the message. Push.
6. **Note the Propagation**: find the Guide's Adopters by their Import (`grep -rl --include=CLAUDE.md "commons/guides/<guide>.md" ~/Projects --exclude-dir=.git --exclude-dir=commons --exclude-dir=worktrees`) and say which are now behind. A Guide Imported by the dotfiles `CLAUDE.md` reaches every project without an Import, and a Skill is loaded from the Commons, so for those search the Adopters' docs instead (`grep -rli --include='*.md' "<topic>" ~/Projects --exclude-dir=.git --exclude-dir=commons --exclude-dir=worktrees`): what falls behind is a Local copy or a Deviation the Revision has made stale. Draft one issue per Adopter, or one Portfolio issue if several need coordinating (Portfolio, *Where work is tracked*), and open them once the owner agrees.

## Parallel run

An inbox too large for one session (both Sweeps of 50 or more Lessons have needed it) runs as groups of Guides, one agent each, every agent doing *Per Guide* for its own Guides and pushing straight to `main`. Launching, briefing and cleaning up follow the Agentic development Guide's [agents in parallel](~/.claude/commons/guides/agentic-development/agents-in-parallel.md); what a Sweep adds:

- **You keep** *Startup*, the clusters held for a grill, the Known traps pass and *Completion*. Group by Guide, keeping a Skill with the Guide it depends on (`grind-issues` with Agentic development).
- **Worktrees come from the Commons checkout.** The harness makes an agent's worktree from the session's working directory (as `grind-issues`, step 0), so start from inside the repo, or create the worktrees yourself and name each in its brief.
- **Every brief names** the held clusters, which no group touches, and the one group (or you) that owns each file several groups could touch: `MAP.md`, `CONTEXT.md`, the dotfiles.
- **Pushes loop**: `git fetch origin`, `git merge origin/main` (never rebase: [catching up with `main`](~/.claude/commons/guides/agentic-development/catching-up-with-main.md)), `git push origin HEAD:main`; on a rejection, again.
- **A Lesson re-addressed to another group's Guide is reported, not left.** The owning group may already have finished, so the agent tells you and you route it, or decide it yourself at the end.

## Known traps

Every Known trap in the Guides, in their detail files (some have a `## Known traps` section of their own; `grep -rln "Remove when" ~/Projects/commons/guides` lists every file with a trap), and in the dotfiles (`claude/CLAUDE.md` and the files under `claude/harness/`):

- **Is its *remove when* met?** Check it against the world rather than recall: the installed tool's version, the upstream issue's state. If met, remove the trap (a Revision).
- **Is its cause still right?** For a harness or machine trap, check the stated cause against the live environment (which shell the Bash tool runs, which version is installed), not only its *remove when*: a fix can work for the wrong reason, and the wrong reason hides the cause's other consequences.
- **Can it move up the ladder** (`CONTEXT.md`, *Known traps are the weakest fix*)? Name the hook, CI check, Skill step or Convention that would replace it, and draft the issue that would build it.

Commit removals per Guide, as above.

## Imports

Every Imported Guide costs context in every session of the Adopter that Imports it, so each Import has to earn its place. For each Archetype or Stack Guide an Adopter Imports (`grep -rn --include=CLAUDE.md "commons/guides/" ~/Projects --exclude-dir=.git --exclude-dir=commons --exclude-dir=worktrees`; the Guides the dotfiles Import for everyone are out of this pass, save the last check):

- **Does the Adopter sit in the Guide's Reach?** Read the Reach line against what the repo is, from its `CLAUDE.md`, its scope, its design and its code, not from its name or Group. A Reach that takes in a kind of project its Stances don't fit is a Revision of the Reach, not a reason to keep the Import.
- **Do the Guide's Stances bite there?** Name one place in the repo where each would change a decision. An Import none of whose Stances bites is a candidate to remove, or to narrow to the part of the repo it covers.
- **Is an Import missing?** An Adopter in a Guide's Reach without its Import is Drift, unless its `CLAUDE.md` records a Deviation.
- **Is a global Guide Imported again?** An Adopter that Imports one of the Guides the dotfiles Import for everyone gains nothing from it, and would keep loading that Guide if the dotfiles dropped it: a candidate to remove.

Draft one issue per Adopter whose Imports should change, and open them once the owner agrees, as for Propagation.

## Completion

1. **Report on the sweep's issue** in one comment: per Guide, what was promoted, rejected, dropped and left waiting (with commits), the grills recommended, the traps reviewed, the Imports reviewed, and the Propagation issues opened.
2. **Do a Lesson pass on the Sweep itself** (the four Signals): where this Skill, the Lessons README or the format got in the way, record a Lesson addressed to it. The next Sweep promotes it.

## Rules

- **One Guide at a time, one commit per Guide.** Never leave a Lesson promoted in the Guide but still in the inbox, or the other way round.
- **Every Lesson ends deleted** (or explicitly waiting). What lasts is the Guide text, the commit message and the Origin.
- **Read the Origin, don't trust the claim.** A Lesson is one agent's account; the evidence decides. Three cases where the Origin isn't enough:
  - **An Origin more than a few days old** can be behind the Adopter, which kept working on the mechanism after writing the Lesson. Read the Adopter's current implementation of it (its code or docs at `main`) beside the Origin, and promote the form that is running. This holds for a grill on a Guide's Lessons too.
  - **A claim about an external tool's behaviour** is checked against the tool's own documentation too: an Origin can agree with a wrong fix (*existing thinking is read, not recalled*, Project knowledge Guide: [domain claims](~/.claude/commons/guides/project-knowledge/domain-claims.md)). For a tool installed on the machine, also run it and compare its version with what the project needs: a stale tool can be the real cause, with Origin and docs both looking consistent.
  - **An Origin that doesn't show the claim** (a sub-agent's trap, citing the PR it was working on) leaves the mechanism as the evidence: check it directly.
- **Public repo.** Check each diff for private details before pushing.
