---
address: guides/emergent-systems/runs.md
origin: samthorold/rinsanity#174
signal: gap
---

When an input process is calibrated against lines on its output's mean and spread together (e.g. annual catastrophe loss per unit of value, and its coefficient of variation), the lines can rule out a shape parameter on their own. That happens once the process is bounded, for example by a damage fraction capped at a total loss. In the case that taught this, the design's heavy-tail index range (about 1.25–1.5) couldn't put the mean and the spread inside their lines together, at any scale. Only the source's point estimate (2.0) could.

A quick scan of the input's own ground-up statistics across its parameters, without running the model, found this in seconds. Searching inside full model runs would have taken much longer and mixed in the market's response. Scan the input's statistics against the lines first, then run the model.
