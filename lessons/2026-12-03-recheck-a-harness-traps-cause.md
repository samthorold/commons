---
address: skills/sweep
origin: samthorold/dotfiles@7126830
signal: contradiction
---

The Known traps pass checks each trap's *remove when*, but not its stated cause. A dotfiles trap blamed fish for globs failing with "no matches found" for weeks, while the Bash tool in fact runs zsh (`$ZSH_VERSION` is set): the fix it gave (quote globs) happened to work, so nothing caught it, but its explanation missed zsh's other difference (no word-splitting of variables), which then cost an Adopter time. The pass could re-check a harness or machine trap's cause against the live environment, not only its *remove when*.
