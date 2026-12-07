---
address: guides/emergent-systems.md
origin: samthorold/rinsanity#191
signal: trap
waiting: the grill on the substrate Stance and how an emergent model is tested (portfolio#47)
---

A change that adds random draws to a seeded simulation's single shared generator shifts every draw after them, so every later event on every seed moves. Fast tests pinned to one seed's trajectory then break for reasons unrelated to the change. Here, a new set of belief-side draws (each agent's sampled view of attritional losses) broke an insolvency-path test, the guarantee-fund tests and an adverse-development test.

Drawing the new randomness off a fork of the generator, one that doesn't advance the main stream, kept those trajectories where they were. Only what the change itself affects moved. Two things follow:

- Randomness an agent uses for its own beliefs or estimates, rather than the world's events, belongs on its own stream from the start.
- Moving trajectories this way is not "the trajectory moved, so widen the test" (the Lesson on any change moving every trajectory). It is avoidable churn that hides which tests the change itself moved.
