# Project knowledge Guide: scope comes first

How to apply the Stance *scope comes first*, from [the Project knowledge Guide](../project-knowledge.md#stance-scope-comes-first), which states the Stance. The terms are in the Commons' `CONTEXT.md` (*Scope*).

## Why, in full

A project that states no purpose, or that states a method as its purpose, has no edge. Its domain grows towards the whole real-world system, every mechanism the domain mentions becomes something to build, and nothing can say a piece of work has wandered. Machinery built to catch that afterwards (a tree of hypotheses, a register, reviews of what is Due) grows with the project and doesn't bound it. One purpose, agreed before the work starts, does: "which part of the scope does this serve?" is asked when work is proposed, before any of it is done. A modelling paper makes the same point: the purpose "can act as a kind of filter… whether an element of the real system is possibly important" (Edmonds et al. 2019, *Different Modelling Purposes*, JASSS 22(3) 6, read in full).

## How to apply

- **The owner sets the scope, and it is agreed at the project's outset**, before work on it starts. An agent drafts one only when asked, and never changes it: a change to the scope is the owner's. Work the scope doesn't serve is Drift, not a reason to widen the scope.
- **It lives in `docs/scope.md`, Imported from the Adopter's `CLAUDE.md`** (`@docs/scope.md`), so it loads in every session and has one home; `CLAUDE.md` stays a map. Everything else (the domain, the system design, the epics) refers to it rather than restating it.
- **What it holds:**
  - **The purpose**: one, in a sentence or two. It may be to build something (a given game) or to test a hypothesis.
  - **For a hypothesis-type scope, what would prove the hypothesis and what would refute it**, stated before the work starts, so the goalposts can't move with the results. The project is complete when one of them is shown.
  - **The existing work the purpose rests on, as pointers only**: where the prior work, the literature or the established models are (links, citations, the project's research notes), each read, not recalled (*existing thinking is read, not recalled*). Their content isn't copied into the scope: it loads in every session, and an agent only needs to know where to find them.
- **A scope is a purpose, never a Stance or a strategy.** "Behaviour emerges from the agents' rules, nothing hardcoded" is the Emergent systems Guide's Stance being followed, not a reason the project exists. A scope that only restates a Stance, or a modelling strategy (realism, simplicity), has no edge.
- **The scope sets how far each layer reaches.** The domain holds what the scope needs from the world, sourced. Sources may be read widely; only what the scope needs is written into the domain. The design carries the mechanisms the scope needs, and no more.
- **Every level below takes its scope from the project's:**
  - An **epic**'s body states which part of the project scope it serves.
  - An **open session** or a **grill** agrees its own scope with the owner at its start, derived from the project scope, and keeps to it.
  - An **issue**'s *What to build* follows from the project scope, and an issue isn't `ready` until its scope is clear (Global Guide, *Issues*).
- **A project with no scope yet** gets one before anything else: the owner sets it, and work waits for it.
