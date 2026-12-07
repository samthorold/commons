---
address: guides/emergent-systems.md
origin: samthorold/rinsanity#69
signal: trap
waiting: the grill on the substrate Stance and how an emergent model is tested (portfolio#47)
---

Turning a phenomenon test into one that stores its reading: a test that asserted inside its per-seed loop has to be restructured to collect every seed's value first and record once, or the first seed outside the line panics and no reading is stored. And a reading file left from an earlier run survives when a later run panics before recording, so each file needs the commit it was read on, and CI must start from an empty readings directory, or a stale reading passes as current.
