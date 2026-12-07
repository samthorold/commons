# Agentic development Guide: agents implement test-first

How to apply the Stance *agents implement test-first*, from [the Agentic development Guide](../agentic-development.md#stance-agents-implement-test-first), which states the Stance.

## Why, in full

An agent working unattended needs an objective signal of done that it didn't shape to fit its own code. A test written before the code pins down the intended behaviour while the agent still only knows the intent; tests written after tend to describe whatever got built, bugs included. Small red-green steps also keep each change small enough to diagnose when it goes wrong, and leave a suite that lets the next agent change the code safely.

## How to apply

- for every feature or bug fix in code, whether in a Skill-driven run (e.g. `grind-issues`) or not. A bug fix starts with a test that reproduces it. Where the Archetype makes exact assertions hard (stochastic simulations, search), test properties, invariants or seeded runs rather than skipping the test. A change that is only prose (a Guide, a doc, a scope) has no failing test to write first and isn't under the Stance.
- **A test that guards an absence** ("no model call's input contains X") is shown to fail by planting what it guards against, then reverting. Where nothing can put X into the input yet (a parallel slice hasn't widened it), the guard passes vacuously: say so in the PR, and whichever of the two slices lands second plants X again. *Why:* a guard that has never been red guards nothing, and planting X once the input could hold it is also how a real defect in the newly shown input gets found.
