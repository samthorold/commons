---
address: guides/emergent-systems.md
origin: samthorold/rinsanity#135
signal: gap
waiting: the grill on the substrate Stance and how an emergent model is tested (portfolio#47)
---

A fast test that needs a case to arise in a stochastic model is tempted to pick a seed where it does, then assert that it did. That checks the trajectory, not the rule. Any change to the model moves every trajectory, so the test fails or gets widened with nothing wrong. Build the case into the fixture so it can't fail to arise instead: in the case that taught this, a founder starting with zero capital is certain never to write. The test can then assert the exact consequence (a syndicate that never wrote holds no experience). Show the exact check can fail by breaking the model on purpose, for example crediting all writing to one syndicate, before trusting it.
