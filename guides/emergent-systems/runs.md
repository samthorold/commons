# Emergent systems Guide: running the model for readings

Conventions for three jobs: comparing options on shared seeds, sizing a sweep of runs, and reading the model against real figures. Detail for [the Emergent systems Guide](../emergent-systems.md#running-the-model-for-readings).

## Comparing options on shared seeds

- Running two options forward on the same seeds (common random numbers) cancels their shared luck only while the draws land on the same things. Once the runs differ by one item (one card bought instead of another, one actor added), a draw over a collection (a shuffle, a sample of hidden states or of actors) picks different items from the same seed, and most of the variance comes back.
- Reseeding a sampler per decision doesn't fix it: it aligns the draw, not what it is drawn over. Key each item's draw by its identity instead (each item's place in a shuffle from a hash of the seed and the item), in every sampler the comparison passes through.
- Measure how much the pairing cancels (the variance of the paired difference against independent seeds), split by whether the options diverge, rather than assuming it: one measurement found keyed shuffles cut it to 0.3 of independent for options that stayed alike but only to about 0.7 for options that diverged.

## Sizing a sweep

- A run costs what its state grows to, not what its rules cost. Cells whose worlds collapse to a few actors are nearly free; cells that stay crowded (a monoculture, a growing pile of dead matter, a large reach) dominate, and a short pilot reads the cheap early state before that pile builds up. Pilots sized from a mean or a few early ticks have missed a sweep's cost by 3 to 100 times.
- So size a sweep by its worst cells: pilot the most expensive setting (the largest reach, the densest start) long enough to reach its settled state, and run the worst cells first. A brief for a sweep names that pilot.

## Reading the model against real figures

- **Check the mechanism is live before reading a change.** A change that recasts a constraint, or a re-cut stressed variant, can land where its mechanism never runs: a capital requirement that sits far from binding, a variant that no longer does what it is meant to stress (places nothing, never reaches the state under test). Its readings then say nothing about the change. Check cheaply first, report the margin beside the readings (how far the constraint sits from binding; on how many seeds the state arose), and if the mechanism isn't live, that is the finding.
- **Scan an input's own statistics before running the model.** Where an input process is calibrated against ranges on its output (a mean and a spread together), scan the input's statistics across its parameters without the model first. A bounded process can rule out a parameter range on its own, which a scan finds in seconds and full runs find slowly, mixed with the agents' response.
- **A range drawn from domain sources is an allowance around them, stated as one.** An emergent model never replicates a real system exactly, and sources rarely agree to better than a factor of two (vendor catastrophe models differ that much on one book). A range at the sources' own extremes claims a precision neither side has: it refutes a sound model on noise and invites fitting the model to one study. Set it to catch order-of-magnitude errors; say of each edge whether it is a rule the domain imposes, an observed extreme or an allowance (with its reason); and mark how firm it is (well sourced, or thin and why). What keeps a wide range honest is that the allowance is stated, not presented as the source's.
- **Read a trending series relatively.** Before taking a sign or a level from a real series, check whether its baseline moves (nominal growth, inflation, a market's expansion). If it does and the model has no such trend, read the event against the series' own baseline (growth after event years less growth after the others), not against zero: an absolute reading measures the trend, and a model that stands still passes it.
