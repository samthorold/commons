---
address: skills/sweep
origin: samthorold/commons@3d0c6ca
signal: trap
---

In a Sweep run as parallel groups, a Lesson that one group re-addresses to another group's Guide (the Skill's address check) misses that group's pass whenever the owning group has already finished its Guide. It happened twice in one run: one Lesson reached its new group only because the launcher passed it on by message, and the other was left in the inbox. The re-addressing group should report the move rather than leave it, and the launcher routes the Lesson to the owning group, or decides it at the end of the run.
