---
name: open-session
description: An open design session for a concept that is itself still in question (a new way of working, a vocabulary, what something even is), where splitting it into a decision tree would fix it before it's right. The owner thinks aloud; the agent keeps a running list of the concepts and plays it back; it ends by folding the list into an issue, not by deciding. Use when the user says "open session", wants to think a concept through, or a grill keeps getting reshaped instead of answered. For a design whose concepts are settled and the questions are choices, use grill-with-docs or grill-me.
---

The concepts are what's being worked out, so don't walk a decision tree: splitting the question into branches fixes it before it's right, and a confident recommendation per question gets the question reshaped around your candidate rather than worked.

## How it runs

- **The owner thinks aloud; you hold the concepts.** Keep a running list in a scratchpad file: the concepts in the owner's words, the tensions between them, which cases each was tested against, and what was dropped and why. Tell the owner where it is.
- **Play back where the concepts stand every few exchanges**, not after every one: what's now settled as a working concept, what's in tension, what's open. The playback is what keeps the session and its output usable.
- **Ground yourself in the docs on the session's working branch.** While sessions redraw a design, an epic's body or an earlier session's handoff goes stale first yet reads as the design's summary: treat it as history until it agrees with the branch. An epic whose body is stale says so in its first line.
- **No fixed agenda.** The owner picks where to go next. You may suggest a direction, loosely.
- **Ask only what needs the owner.** Answer from the Commons, the repo's docs and the sources whatever you can answer confidently, and say what you answered. Light recommendations are fine where many concepts are in play, but not on an observation (below); a question that invites acceptance without engagement is not.
- **An observation is a finding, not a problem to resolve.** When the owner names something as not yet identified, or a check shows the design and the built system disagree, record it plainly, with its evidence and no candidate attached, unless the owner asks for one. A candidate offered against it moves the talk to whether the candidate is right, away from the gap. Call something a tension only when two concepts actually pull against each other, not for a plain fact.
- **When the owner asks for your judgement, give it whole**: one argued position, its evidence, where it is weakest, ending in a single candidate. A loose acceptance of it ("most of that makes sense") settles that candidate: record it as settled and play it back, don't ask about it again.
- **Test concepts against real cases**, across projects, and against research already done, read rather than recalled. Cases produced under the flaws being addressed show where a concept is missing, not what it should be. So does the design being replaced: read it for what exists, and before raising a tension from it, check that the tension survives the concepts already settled; drop it unasked if it exists only in the old shape.
- **Your attempts get rejected, and that is the work.** A reformulation the owner calls wordplay is dropped and recorded as dropped.
- **Settled vocabulary goes in when it's settled.** A term the owner agrees can go into `CONTEXT.md` (the repo's, or the Commons') during the session; everything else waits for the end. Agreeing a concept is not agreeing its word: offer each noun you coin as its own question, and until the owner takes it, describe the thing in terms already agreed.

## Ending

Stop at a natural pause. Fold the running list into the issue the session is about (or a new one): any observation first, stated with its evidence, then working concepts, numbered, each with the cases it was tested against; open items, as questions with no answers attached; candidates for further research. A project with no tracker yet gets a working note in its docs instead, marked unsettled (and naming what it supersedes), with its next steps in order, to become issues once a tracker exists, rather than in a tracker meant for cross-project work. Working concepts are not Stances: they go into a Guide or a system design only when a later session or the owner settles them.

Then a Lesson pass (Global Guide, *Lessons*).
