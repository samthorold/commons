---
address: skills/sweep
origin: samthorold/commons@2d107b1
signal: gap
---

The Skill's *Rules* check an external tool's claimed behaviour against its documentation. A trap about a tool installed on the machine also needs the installed version checked against what the project needs. A Lesson blamed `gopls rename` refusing on a large dependency; its Origin and the docs both looked consistent, and only running `gopls version` showed a gopls two years older than the module's Go, which gopls doesn't support. The claimed cause was the stale tool. The rule could add: for a trap about a local tool, run it and compare its version with the project's before trusting the cause.
