---
address: guides/emergent-systems.md
origin: samthorold/rinsanity#114
signal: gap
waiting: the grill on the substrate Stance and how an emergent model is tested (portfolio#47)
---

In an emergent model, a small mechanism change moves every trajectory: a levy of 0.38% of premium changed every seed's run. Two kinds of test then fail with nothing wrong:

- a fast test that checks an emergent property on one chosen seed, such as "someone ran worse than the benchmark";
- an exploration test that asserts a null, such as "no consistent direction across 8 seeds".

The agent's natural repair is to widen the seed or the bar until the test passes again, which fits the test to the result. The Guide says the substrate's exact hypotheses gate and the phenomena report. It could say plainly that a fast test reads only what is exact on any trajectory, and that an exploration records its reading and never asserts one, so that this repair is never needed.
