# Emergent systems Guide

**Reach:** Archetype = emergent systems, any Stack. A system is emergent when **the system-level behaviour that matters can't be derived from the actors' rules, only observed by running them**: agent-based models, ecologies, market models, simulations, and the play and training of game-playing agents. Exact code inside such a system (a search function a test can derive) is ordinary code; the Guide applies to the behaviour that emerges from it.

What the project is for is its scope (Project knowledge Guide, *scope comes first*); these Stances say how an emergent system is built and checked, and none of them is a scope.

Each Stance's *How to apply* and the full text of its Why, and the Conventions for one job, live in their own files under `~/.claude/commons/guides/emergent-systems/`, and this Guide says when to read each. Links are relative to this file.

## Stance: the model never contains its phenomena

- **Stance:** no part of the model produces a phenomenon it is meant to show: no designer-set response curve, amplitude, phase variable or fixed weight stands in for behaviour that should emerge. If a phenomenon doesn't emerge, the cause is looked for in the actors' rules and the substrate, not fixed by adding a mechanism that produces it.
- **Why:** a phenomenon produced by its own mechanism agrees with its parameters by construction, so it can't falsify anything.
- **How to apply:** before adding a mechanism to the model, designing a test scenario, or encoding a behaviour the domain fixes, read [the model never contains its phenomena](emergent-systems/model-never-contains-its-phenomena.md).
- **What would change our mind:** a phenomenon that is outside what the model is for, needed only as a backdrop for the ones it studies, where encoding it is the cheaper honest choice, stated as such in the design.

## Stance: the substrate is the immutable laws the agents act within

- **Stance:** the substrate (the physics, the loss engine, the game engine) is the immutable set of laws within which the agents operate, and it brings about no emergent property itself: emergent properties come from the agents acting within it. Its behaviour is therefore derivable, and it is checked by exact tests on every change (a claim never exceeds its sum insured; energy is conserved), before any emergent finding counts. Anything that can only be stated as a direction (a population recovers after a shock) is emergent: it belongs to the agents, not the substrate.
- **Why:** an emergent finding inherits every error in what it emerges from, and nothing read off the finding can tell.
- **How to apply:** before changing the substrate, adding a law to it, or deciding whether a mechanism belongs to the substrate or to the agents, read [the substrate is the immutable laws](emergent-systems/substrate-is-the-immutable-laws.md).
- **What would change our mind:** a substrate whose laws can't be checked exactly (a stochastic engine whose only check is statistical), where its tests have to be statistical too.

## Running the model for readings

- **Before comparing options on shared seeds, sizing or briefing a sweep of runs, or reading the model or one of its inputs against real figures, read [runs](emergent-systems/runs.md).** It decides that a shared seed's draws are keyed by item, so they stay aligned once runs diverge; that a sweep is sized by a pilot of its worst cell run to its settled state; and that a reading against real figures first checks its mechanism is live, and draws its range as a stated allowance around the sources, relative to a series' own baseline where that trends.

## Lessons

If something in this Guide proves wrong or incomplete while you work, or you hit something another emergent system would also hit, record a Lesson addressed to it (to the detail file, where the Lesson is about how to apply a Stance), as described in `~/.claude/commons/lessons/README.md`.
