---
address: guides/emergent-systems/runs.md
origin: samthorold/rinsanity#171, samthorold/rinsanity#178
signal: gap
---

A slice that recasts a constraint, or re-cuts a stressed variant, can land on a model where its mechanism never runs. The readings then say nothing about the change. Two cases in one calibration run:

- A rule that made a capital requirement bind the writing limit and the distribution floor landed in a market whose capital was already about twenty times its tail loss. The requirement never bound, so almost no reading moved, and the slice couldn't change the scarcity it was meant to create.
- A stressed variant re-expressed as a fraction of the new requirement placed nothing at all. A second writing limit (the per-risk line) set the opening capital at twice the requirement. Every arm read a combined ratio of 0, and the hypothesis read undecided for a reason unrelated to its claim.

Before reading a change or a variant, check cheaply that its mechanism is live: how far the constraint sits from binding (e.g. the ratio of capital to its requirement), or that the variant still does the thing its hypothesis needs (writes business, reaches the state under test on some seeds). Report that margin alongside the readings. If the mechanism isn't live, that is the finding. The slice's readings aren't.
