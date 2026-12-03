---
address: guides/emergent-systems.md
origin: samthorold/rinsanity#58
signal: gap
---

In an emergent system, a test that reads a phenomenon (behaviour observed by running the model over a seed panel, not derived from its rules) never blocks a merge. Its result outside the line is a finding that changes the design (the end-state Stance: a refuted hypothesis revises the design), not a regression, and making it a required check turns every hypothesis into a merge gate, stricter than a declared end state and fatal to a draft one. The Global *Checks and CI* Convention (CI runs exactly the hooks, all of them gating) has no room for this. What seems right: exact tests, substrate invariants included, are hooks and gate as usual; phenomenon tests run in a separate CI job that reports their readings, never fails and is never required. An exact invariant asserted only inside a long phenomenon run is moved to, or duplicated in, a fast exact test so it keeps gating.
