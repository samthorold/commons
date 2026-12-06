# Project knowledge Guide: three layers, written in one language

How to apply the Stance *three layers, written in one language*, from [the Project knowledge Guide](../project-knowledge.md#stance-three-layers-written-in-one-language), which states the Stance.

## Why, in full

Each layer changes for a different reason (the world is understood better; the model changes; the code is refactored), so mixing them makes every change touch everything. A shared language keeps the layers, the issues, the tests and the conversation saying the same thing.

## How to apply

- Each layer reaches only as far as the scope needs ([scope](scope.md)). Sources for the domain may be read widely, but only what the scope needs is written into it: the domain is not the whole real-world system.
- Work at one layer at a time, and write each fact once, at its layer, referencing the others rather than restating them. Create files lazily, only when there is something to write, and conform to the layout a repo already has. The `grill-with-docs` Skill is the Procedure that writes these layers; its `CONTEXT-FORMAT.md` and `SYSTEM-DESIGN-FORMAT.md` are the formats.
- A fact the code defines has the code as its only home, even where a doc talks about it: a default value, or which parameters a search (calibration, tuning, a world search) varies. The design states what the code can't: why a parameter is left out of the search, why a default has its value. A doc that restates the list drifts unseen, still naming a parameter as searched after the code stopped searching it.
- When moving facts out of a doc (cutting a `CLAUDE.md` to a map, cleaning a `CONTEXT.md` down to definitions), check each identifier and claim against the code before giving it its new home (grep every identifier it names), and drop what is false rather than carry it along. Nothing else reads such a doc against the code, so that check is where its drift is found.
