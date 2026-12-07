# Project knowledge Guide

**Reach:** every Stack, every Archetype. The topic is where an Adopter keeps what it knows: its scope, its language, its domain, its design and its code, and what never gets written down separately.

Each Stance's *How to apply*, and the Conventions and Known traps for research, live in files under `~/.claude/commons/guides/project-knowledge/`, and each section says when to read its file. Links are relative to this file.

## Stance: scope comes first

- **Stance:** an Adopter has one scope, its purpose (vocabulary: `~/.claude/commons/CONTEXT.md`, *Scope*), set by the owner and agreed at the outset, in `docs/scope.md`, which its `CLAUDE.md` Imports. Everything comes from it: how far each layer reaches, the epics, and the scope of each open session and grill. A scope is a purpose, never a Stance or a strategy. A hypothesis-type scope states what would prove and what would refute its hypothesis before the work starts.
- **Why:** with one purpose agreed up front, work it doesn't serve is visible when it's proposed, so Drift needs no machinery to define or catch; without one, nothing can say the work has wandered.
- **How to apply:** before starting a project, writing or changing its `docs/scope.md`, opening an epic, or starting an open session or a grill, read [scope](project-knowledge/scope.md).
- **What would change our mind:** scopes that keep being rewritten to fit what the work found, so that they stop bounding anything; or Drift that keeps recurring inside well-stated scopes, which would say prevention isn't enough on its own.

## Stance: durable knowledge goes in source control, not private memory

- **Stance:** anything worth remembering across sessions (workflow, runtimes, known traps, vision, how to work on the project) goes in the repo's `CLAUDE.md` or the docs it points to, never only in an agent's auto-memory. Knowledge that would hold for other projects goes to the Commons as a Lesson, not only into the project's own docs.
- **Why:** private memory isn't committed, reviewed or visible, and drifts out of date unseen.
- **How to apply:** before writing a memory file or a handoff document, read [durable knowledge](project-knowledge/durable-knowledge.md).
- **What would change our mind:** a harness whose memory is versioned and reviewable like the repo.

## Stance: three layers, written in one language

- **Stance:** an Adopter's knowledge has three layers, each with one home:
  - **Domain**: the real-world facts, rules and dynamics the system models, independent of any software. Home: `docs/<domain-area>/` (the project's own name, e.g. `docs/ecology/`).
  - **System design**: our opinion about how to model the domain (which rules we carry forward or simplify, which mechanisms are load-bearing, the concepts, relationships and functional forms), implementation-agnostic. Home: `docs/system-design/` (or `docs/`).
  - **Implementation**: the code. There is no documentation layer for it: if a fact lives in the code, the code is its home.

  Underneath all three is the **ubiquitous language**, `CONTEXT.md` (or a `CONTEXT-MAP.md` pointing to one per context): what terms mean, with no design, implementation or decisions in it. The scope sets how far each layer reaches: the domain holds what the scope needs from the world, not the whole real system.
- **Why:** each layer changes for a different reason, so mixing them makes every change touch everything.
- **How to apply:** before writing to an Adopter's `CLAUDE.md`, `CONTEXT.md` or docs, or creating a docs file, read [three layers](project-knowledge/three-layers.md).
- **What would change our mind:** a project with no domain beyond the software itself (a pure tool), where the domain layer stays empty; that's expected, not a Deviation.

## Stance: there is no decision-record layer

- **Stance:** no ADRs, decision logs or "we chose X over Y" files, and no decisions recorded in issues as the design's home. The *why* of the design lives in the system-design docs, in the present tense.
- **Why:** a decision record is a chronology, from which a reader has to reconstruct today's design out of superseded choices.
- **How to apply:** when about to write "we decided X over Y", or when the design changes, read [no decision records](project-knowledge/no-decision-records.md).
- **What would change our mind:** a decision that has to be audited as of a date (a regulatory or contractual record), which a present-tense doc can't serve.

## Stance: system design justifies itself

- **Stance:** a system-design doc states each load-bearing mechanism as it is today, why it has that shape (the domain fact or constraint that forces it), and why the obvious alternative fails, as a standing property of the design.
- **Why:** an agent that doesn't know why a shape is load-bearing will simplify it away.
- **How to apply:** before writing or revising a system-design doc, read [system design](project-knowledge/system-design.md).
- **What would change our mind:** design docs that grow so long agents stop reading them; then split by area, but keep the present tense.

## Stance: existing thinking is read, not recalled

- **Stance:** every claim in the domain layer, every claim about prior work, and every framework, model or paper cited in design work (a grill, an open session, a scope, or any recommendation or evaluation of an approach, a method or a technology, wherever it is asked) is grounded in a source read first, cited, with a note of evidence quality: what was read in full, what only as an extract (a fetch tool's answer about a page, with the cited passages quoted, not the page read line by line) or an abstract, and what the sources leave open. Deferring to existing thinking is the default, not something done when asked. Only then is it carried into the design.
- **Why:** an agent's own reading of how the world works, or of what others have written, is fluent and often wrong, and a design built on it inherits the error with no trail back to check. Labelling a citation "recalled" doesn't fix it: reading it does.
- **How to apply:** before writing a domain claim, citing existing work, evaluating or recommending an approach, a method or a technology (in a conversation too, not only a grill), or offering categories in a design (an enum of roles, kinds or statuses), read [domain claims](project-knowledge/domain-claims.md); before briefing research, read [research](project-knowledge/research.md).
- **What would change our mind:** a domain the project defines itself (a game's rules), where the rules are the source.

## Research lands as an opinion and a signpost

- **Before briefing or running research (researchers, a deep-research run, web fetches), or deciding what of its output to keep, read [research](project-knowledge/research.md).** It decides how a brief is written, that research lands as an opinion at its layer with a signpost to its sources while its working folders go uncommitted, and holds the Known traps of a research agent's web tools.

## Lessons

If something in this Guide proves wrong or incomplete while you work, record a Lesson addressed to it (to the Stance's detail file, where the Lesson is about how to apply it), as described in `~/.claude/commons/lessons/README.md`.
