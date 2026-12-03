# Emergent systems Guide: running the model for readings

Conventions for two jobs: comparing options on shared seeds, and sizing a sweep of runs. Detail for [the Emergent systems Guide](../emergent-systems.md#running-the-model-for-readings).

## Comparing options on shared seeds

- Running two options forward on the same seeds (common random numbers) cancels their shared luck only while the draws land on the same things. Once the runs differ by one item (one card bought instead of another, one actor added), a draw over a collection (a shuffle, a sample of hidden states or of actors) picks different items from the same seed, and most of the variance comes back.
- Reseeding a sampler per decision doesn't fix it: it aligns the draw, not what it is drawn over. Key each item's draw by its identity instead (each item's place in a shuffle from a hash of the seed and the item), in every sampler the comparison passes through.
- Measure how much the pairing cancels (the variance of the paired difference against independent seeds), split by whether the options diverge, rather than assuming it: one measurement found keyed shuffles cut it to 0.3 of independent for options that stayed alike but only to about 0.7 for options that diverged.

## Sizing a sweep

- A run costs what its state grows to, not what its rules cost. Cells whose worlds collapse to a few actors are nearly free; cells that stay crowded (a monoculture, a growing pile of dead matter, a large reach) dominate, and a short pilot reads the cheap early state before that pile builds up. Pilots sized from a mean or a few early ticks have missed a sweep's cost by 3 to 100 times.
- So size a sweep by its worst cells: pilot the most expensive setting (the largest reach, the densest start) long enough to reach its settled state, and run the worst cells first. A brief for a sweep names that pilot.
