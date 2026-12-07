# Emergent systems Guide: the substrate is the immutable laws the agents act within

How to apply the Stance *the substrate is the immutable laws the agents act within*, from [the Emergent systems Guide](../emergent-systems.md#stance-the-substrate-is-the-immutable-laws-the-agents-act-within), which states the Stance.

## Why, in full

An emergent finding inherits every error in what it emerges from, and nothing read off the finding can tell: a wrong substrate produces artefacts that look like phenomena. Because the substrate is fixed laws, not behaviour, what it does can be derived, so it can be checked exactly, every time it changes, rather than observed. That's what makes it safe to build on.

## How to apply

- **Every law of the substrate has an exact test**, run on every change (the fast test lane): a conservation law, a bound, a closed-form relation on a few agents. Any one counterexample fails it.
- **A floor is checked per store, with no tolerance; a total is checked only for closure.** A floor read on an aggregate ("the pool across cells never goes negative") can't see one store overdrawn while the total stays positive, so it is checked on every store. Rounding never draws a store below zero: a share is capped at what its store holds, which changes nothing, bit for bit, wherever the store covers it. Totals check closure (sum in equals sum out, within its tolerance).
- **When a change adds or moves a flow, check each exact test's arithmetic counts it**, not only that the test still passes. A test that reads a budget over one step can go on passing after a new cost lands outside the step it reads.
- **A behaviour that can only be stated as a direction is not substrate.** If a check of the substrate has to be read over a seed panel (a spread falls as the pool grows; a population recovers), the thing it checks emerges from the agents. Either move the mechanism out of the substrate, to the agents, or restate the law so it can be checked exactly.
- **The substrate has no switches.** Every mechanism the domain grounds runs in every world; one it doesn't ground is not in the code. A mechanism kept off "until a reading recommends it" is adoption by result: which laws run becomes a parameter tuned until a phenomenon appears, which is the phenomenon built in (*the model never contains its phenomena*), and readings pile up switch on switch while the laws that actually run never change.
- **Setups differ in their starting state and inputs, never in the laws.** A stressed or forced case (a founder with no capital, a severe year) is built into the starting state or an input, so the substrate's exact tests still cover it.
- **Which mechanism causes a phenomenon is read from what the run records, not from a run with the mechanism removed.** The model records enough about each mechanism's part (its flows, which agents it touched, when) to attribute an outcome. A world without the mechanism is one the domain never observes, so a reading there tests the model's own explanation, with no source to compare it against.
- **Changing the substrate changes every finding built on it.** A finding read before the change says nothing about the model after it.
- **Where the Adopter's own language already uses "substrate"** (the medium agents grow on, in an ecological model), it names this part its own way ("the physics") and records the mapping in its `CONTEXT.md`, so the two senses don't merge.
