# Project knowledge Guide: the system design states its end state as hypotheses

How to apply the Stance *the system design states its end state as hypotheses*, from [the Project knowledge Guide](../project-knowledge.md#stance-the-system-design-states-its-end-state-as-hypotheses), which states the Stance.

## Why, in full

An end state is never certain. A mature project then drifts into local optimisation, each step judged against the last result instead of against where the work is going. Declaring rules before the readings makes that Drift visible as a declared value that changed with no design change. Status kept in the design would turn the design into a chronology.

The same declared rules are what let work on the design go on in the background: an agent judges its own change against them, without the owner in the loop. Early in a design that guard costs more than it saves, because the concepts are still being found and iteration matters more than Drift; so the guard starts when the owner hands the design over. Projects are always somewhat in flux, and that is expected. The trouble comes from a design still in flux being worked as if it were declared.

## Draft and declared

- **An end state is a draft until the owner declares it.** While the owner is designing in the loop, hypotheses, reading rules and thresholds are design like any other, rewritten freely as the concepts settle, and no reading binds them. A draft is a normal state, often a long one, not a failing. The system design says which it is (draft or declared).
- **Declaring needs a register that can be derived.** Every hypothesis has a test that stores its reading where a program can read it (a long run writes a small results file beside its report), so the register can be derived and an agent can judge its work without the owner. The owner declares when they have such a design and want it worked on; from then on, everything below applies.
- **A concept found wrong sends it back to draft.** The owner takes the design back into the loop, the hypotheses over the old concept are rewritten with the design, and the end state is declared again when it is ready to hand over. Only the owner moves an end state between draft and declared: an agent that finds a concept wrong reports it, and doesn't rewrite the hypotheses itself, since a rewrite on an agent's own judgement is the Drift the guard exists to catch.
- **A reading taken before its rule was declared** (a calibration run, an audit, a reading under an earlier rule) is not a reading of the hypothesis and sets no status, but it isn't dropped: it shows as the row's last reading, marked as not under its rule, with a link, and the row stays Due.

## Hypotheses

- Where the domain is sourced, a hypothesis is a domain phenomenon the model should reproduce, and its rule uses the domain's empirical range (supported inside it, refuted wholly outside, undecided if it straddles), citing the number rather than restating it. A threshold of our own is set only where the sources give none, and a hypothesis no source supports is a candidate to drop: unsourced hypotheses are the ones that drift.
- A refuted hypothesis changes the system design, and that change is how a declared end state is revised. Declared values change only together with such a change.
- Between revisions, grain only gets finer. A hypothesis may be replaced by finer ones under the same part of the end state. A replacement that goes up a grain or sideways is a design change.
- A link means relevance, not sufficiency. Supported children don't make their parent supported: the parent is resolved only by its own test.
- A hypothesis that credits a mechanism for an outcome is two hypotheses. Joined with *and* ("plays stronger, by doing X more often"), the rule leaves a cell that more readings can't move: the outcome holds and the mechanism doesn't. Before the first reading, split the mechanism into a finer hypothesis under the parent, read the parent on the outcome alone, and read the child on the mechanism with an instrument the candidate doesn't judge itself (the incumbent's judgement, with the candidate's own view reported but not ruled on).
- Where the end state's parts are pursued one at a time, order them by what each gap costs in the outcome (measured loss attributable to it, frequency × size), not by what an instrument says is missing: an idea a system lacks that rarely changes a decision costs nothing, and ranking by absence lets the instrument that happens to read lowest, or a broken one, set the agenda. Instruments of absence are candidate explanations for the largest loss.
- A supported hypothesis doesn't move into the domain layer. Domain facts come from sources about the world.

## Reading rules

- **A threshold states its derivation beside it**: what a correct system would read, or what change would matter. One without a derivation is provisional and says so; round numbers set against whatever the instrument showed at the time are otherwise read later as load-bearing.
- **A threshold about a gain is stated relative to the champion's reading on the same instrument**, not as an absolute. An absolute one is calibrated against the baseline of the day, and an instrument change can leave the champion near or past it, so the rule no longer tests what it was written to test. Where an absolute threshold stands and the instrument changes, read the champion on the new instrument before any candidate; a restatement then is a change to the end state made before the candidate is read, never after.
- **A rule that rules by its instrument's error says how the error is computed**, above all the unit treated as independent: observations within one run (moves in a game, events in a session) are correlated, and an error counted per observation turns noise into a status. The instrument computes it before the first reading under the rule, since adding it mid-reading is an instrument change made where it can bend the result.
- A reading declares its size or its stopping rule before it runs, as part of its reading rule. A reading that leans one way without crossing its line is undecided: read again on fresh runs, judged alone, or use a sequential rule that keeps going until it crosses a declared bound. Adding runs to the same reading until it crosses the line is not a reading.
- A reading rule says the window it reads over and the points it is read at (back-to-back windows from a stated start, the latest ended window giving the status). A register derived on every view keeps no memory of when it last read, and fixed points stand in for that memory. A rule read over the whole history ("refuted by any missed day") is refuted for good by one bad day.
- A clause whose scope depends on a baseline ("on a case already below the baseline, …") states the rule alone, and the test or report computes which cases it covers. Cases named beside it are labelled as examples, never as the list: a list worked out by hand misses cases, and where one went out with the rule, the rule is what was declared.

## Which way an instrument can rule

A rule rules only in the directions its instrument can see, and says so.

- Where an instrument's error runs one way, the reading rule is asymmetric. Use is biased upward while the only user is also the builder, who opens the product to check their work as well as to use it: a window busy with development can refute (if even the builder doesn't open it, that is strong evidence) but never support, and *supported* needs a quiet window, declared by commit frequency. Filtering out the days with commits doesn't work during active development, because it excludes nearly every day.
- A search for a counterexample (an exploiter trained against a frozen player, a fuzzer, an adversarial search) rules only where it finds one. Not finding one is bounded by the searcher's strength, not the system's, so a null reads *undecided* ("not found by a searcher of this form and size"), and the rule states the searcher's size and budget.
- A sequential rule declared before its panel's sensitivity is measured has only one bound: reaching the failure count may mean only that the panel couldn't see the effect, so it stops as *undecided*. Measuring the sensitivity is what earns the rule its other bound, and the instrument takes the failure bound's meaning from the rule rather than hard-coding it.
- Tests near the top are often cheap, coarse necessary conditions (e.g. "a game against a mock human ends in under ten minutes"). They can refute but not confirm, and they run on every change.
- **A hypothesis whose only test is one slow, coarse reading gets a ladder of rungs**, ordered by cost: exact arithmetic, then rules on a few actors, then an early window of one run, then the full panel with a sequential stop. Each rung below the top is a necessary condition that can only refute, the next runs only once the cheaper ones hold, and only the top can support. A failed rung gets a fix designed against that rung, and the register can show the highest rung passed. *Why:* most failures of a slow reading are visible in its first few percent, or in arithmetic on one actor, and one full reading per diagnosis iterates at the slowest rate there is.

## Instruments

- **Before accepting that a change didn't get through, check the instrument can register it at all**: tabulate what its perturbation actually does on real cases. A perturbation that falls where even a correct model would barely respond makes the reading about the instrument. Fixing an instrument after a failed reading looks like moving the line, so the fix rests on a defect shown from the instrument's own definition and the data, never from a candidate's score, and is recorded in the design before the re-read.
- **An instrument prints the quantity a rule reads more precisely than the rule's line**, with the error the rule names, or marks which side of the line it falls. A value printed exactly on the line can't say *supported* or *refuted*, and only a deterministic run can be replayed to settle it.
- Tests stay in the suite whatever the status. A status holds only for the implementation it was read on.

## The register and Due

- A derived register learns from outside that what a hypothesis was read on has changed: a running system can't see a change to its own code. Feed the change in (commit history through an admin command, marking the paths the design names), and name in the design any change made only through configuration (switching a model), which commits don't show.
- The change a hypothesis is read on is a change to what runs. The paths the design names leave out the tests, recorded fixtures and dev tools beside the code, by the Stack's conventions for them (in Go, `_test.go` files and `testdata/`, which the toolchain never builds in). Matched by directory prefix, every test-only change, harness fix or re-recording makes hypotheses Due, each has to be deferred by hand, and a Due raised by a real change can't be told from the noise. A recording made for a changed act still lands in the same commit as the change to the act, so nothing that matters is lost.
- A file a hypothesis names as its setup (a hand-authored scenario, a world description) is part of what it is read on: a change to it makes the hypothesis Due, even though it touches no mechanism or instrument the Due triggers name.
